# B1 — Sales / Supplier Invoice / GL Reconciliation Exception Mart

Internal design spec — draft v0.3
Owner: me (still the only person who's touched this, so "review" below just means I reread it)
Last touched: 2026-07-11

## Why this exists

Three source extracts feed our COGS close: register-level sales (`pos_sales`), what
suppliers billed us (`supplier_invoices`), and what actually landed in the ledger
(`gl_extract`). None of these agree perfectly, on purpose or by accident, and right
now reconciling them is a manual VLOOKUP exercise that eats about a day and a half
of close. This spec is the design for a small local exception mart that surfaces
the mismatches instead of a person eyeballing three spreadsheets.

Scope note: this is the detection + triage layer. It does NOT auto-correct GL
entries or push anything back to the source systems. Output is a worklist a human
clears.

---

## 1. Schemas

These are hand-modeled off the actual extract layouts we get today, not a
textbook AP schema — a couple of the fields below exist because the source
system is weird, not because I'd design it this way from scratch. Keeping the
quirks in rather than "fixing" them on ingest, because the exception logic
actually depends on some of them.

### 1.1 `pos_sales`

```sql
CREATE TABLE pos_sales (
    sale_id       VARCHAR PRIMARY KEY,  -- format: STR<store>-<yyyymmdd>-<seq4>, encodes store so I can eyeball it in a CSV
    store_id      VARCHAR NOT NULL,
    sku           VARCHAR NOT NULL,
    sale_date     DATE NOT NULL,        -- source sends MM/DD/YYYY text, coerced on load -- see loader note below
    qty_sold      INTEGER NOT NULL,
    unit_price    DECIMAL(10,2) NOT NULL,
    ext_amount    DECIMAL(12,2),        -- NOT recomputed on load, trust source math (bit us once, see 6. TODO)
    pos_batch_id  VARCHAR NOT NULL,     -- overnight batch id, this is what ties a sale to a GL posting run
    void_flag     BOOLEAN DEFAULT FALSE
);
```

### 1.2 `supplier_invoices`

```sql
CREATE TABLE supplier_invoices (
    invoice_id     VARCHAR PRIMARY KEY,
    supplier_id    VARCHAR NOT NULL,
    po_ref         VARCHAR,             -- nullable on purpose: drop-ship invoices legitimately have no PO
    sku            VARCHAR NOT NULL,
    invoice_date   DATE NOT NULL,
    qty_billed     INTEGER NOT NULL,
    unit_cost      DECIMAL(10,2) NOT NULL,
    invoice_amount DECIMAL(12,2) NOT NULL,
    payment_terms  VARCHAR,             -- free text ('net30','Net 60','NET-90'...) casing is inconsistent in source, don't trust it raw
    gl_batch_ref   VARCHAR              -- should map to gl_extract.batch_ref, sometimes doesn't (fault type)
);
```

### 1.3 `gl_extract`

```sql
CREATE TABLE gl_extract (
    gl_entry_id  VARCHAR PRIMARY KEY,
    posting_date DATE NOT NULL,
    period       VARCHAR NOT NULL,      -- YYYYMM close bucket, this is the field cut-off rules key off of, not posting_date
    account_code VARCHAR NOT NULL,
    debit_amt    DECIMAL(12,2) DEFAULT 0,
    credit_amt   DECIMAL(12,2) DEFAULT 0,
    source_ref   VARCHAR,               -- supposed to carry invoice_id or sale_id back-reference, populated inconsistently upstream
    batch_ref    VARCHAR
);
```

Manual call: `source_ref` is a single free-text field trying to reference two
different ID spaces (invoice or sale). A "cleaner" design would split this into
`source_invoice_id` / `source_sale_id`, but the upstream GL export genuinely only
gives us one column, so modeling two columns here would just mean writing a
parser to guess which one to populate — more moving parts, not less. Kept it as
one column and match logic handles the ambiguity (see 3.1).

### Design Notes — DuckDB vs. a real SQL server

Went back and forth on this for a while, writing it down so I don't relitigate
it in a month.

**Why DuckDB for the mart:**
- This whole thing runs as a batch job against three flat extracts, once a day
  at most, by one analyst (me). There's no concurrent-writer story to support.
- The exception detection queries are basically OLAP — group-bys, window
  functions for aging, anti-joins for orphan detection. DuckDB's columnar
  engine is just faster for that shape of query than row-store Postgres would
  be at this data size, with zero tuning.
- Single-file `.duckdb` mart means the whole exception history — including
  cleared/resolved rows, which is our audit trail — travels as one file. Easy
  to hand off, easy to snapshot before a schema change, easy to nuke and
  rebuild in five minutes if I mess up a migration.
- No server process to stand up, patch, or get IT to provision. For a
  spec-stage / single-analyst tool that's a real cost avoided, not a
  nice-to-have.

**Where it actually loses to a full SQL server (being honest about this):**
- No real concurrency control. If this ever needs two analysts triaging
  exceptions at the same time, DuckDB's single-writer model becomes a problem
  fast — we'd be fighting file locks, not rows.
- No row-level security / user auth story. Right now "access control" is
  "the file lives on my machine," which does not scale past me.
- No native replication or point-in-time recovery like you'd get from a
  managed Postgres/SQL Server instance. Backup right now is "copy the file
  somewhere," which is fine until it isn't.
- If this exception mart ever needs to be a system multiple teams write to
  (not just read from), we're migrating to Postgres at that point, full stop.

Net call for B1: DuckDB is the right tool for what this actually is today — a
single-analyst batch reconciliation aid — not for what it might become. If
usage grows past one person triaging exceptions, this section needs a rewrite,
not a patch.

---

## 2. Fault Taxonomy

Faults are seeded deliberately into a test set of the three extracts above so
the detection rules (section 3) can be validated against a known-truth answer
key before they touch anything real. Total seeded: **50**.

| Fault type                 | Count | Share |
|-----------------------------|:----:|:-----:|
| Duplicate records            | 14   | 28%   |
| Cut-off timing faults         | 12   | 24%   |
| Price-tolerance breaches      | 15   | 30%   |
| Orphaned references           | 9    | 18%   |
| **Total**                     | **50** | 100% |

Breakdown isn't arbitrary — weighted toward price-tolerance and duplicates
because that's what the last two actual month-end closes turned up most of.
Orphaned refs are rarer in real life but nastier when they happen (they mean
someone can't tie a GL debit to *anything*), so kept a meaningful sample even
though the count's smaller.

**2.1 Duplicate records (14)**
- 9x exact-duplicate supplier invoices — AP re-keyed the same invoice during a
  month-end catch-up session, invoice_id differs but supplier_id/sku/amount/date
  are identical. (This is the boring, common case.)
- 5x duplicate POS sale lines from register batch resubmission after a network
  drop mid-batch — same sale_id *should* have deduped it but the resubmit
  regenerated a new sale_id with the same store/sku/timestamp. Catching this
  one requires matching on the tuple, not the key.

**2.2 Cut-off timing faults (12)**
- 7x supplier invoices dated within the close period but not posted to GL
  until the following period (classic late-posting AP cutoff issue).
- 5x POS sales recorded with a sale_date of the 1st of the month that actually
  belong to the prior period's overnight batch — a register clock drift issue
  at two stores that got flagged in ops but never fully fixed upstream.

**2.3 Price-tolerance breaches (15)**
- 10x unit cost on the supplier invoice diverges from the contracted PO price
  beyond tolerance (see 3.3) — half of these are legitimate supplier price
  increases that never got a PO amendment, not "errors" exactly, but still
  need a human to clear them.
- 5x POS unit price overrides at the register beyond the allowed markdown
  tolerance — manager override codes used without matching approval record.

**2.4 Orphaned references (9)**
- 6x supplier invoice `gl_batch_ref` pointing to a batch that doesn't exist in
  `gl_extract` at all (batch either never ran or ran under a different id —
  haven't fully root-caused this one, see TODO).
- 3x GL entries where `source_ref` doesn't match any `invoice_id` or `sale_id`
  in either source table — these are the ones that actually worry me, because
  it means a real debit/credit is floating with no traceable origin.

---

## 3. Exception Rule Definitions

### 3.1 Three-way match

Ties a POS sale line to the supplier invoice that billed the COGS for it, and
to the GL entry that recorded that cost. Match keys: `sku` + a date window
(not exact-date, because invoice and GL posting lag sale date by design) +
approximate quantity.

```sql
-- three_way_match.sql
-- Why LEFT JOINs all the way through instead of INNER: an INNER join here
-- would just silently drop rows with a missing leg, which is exactly the
-- case we need to flag (orphan / missing-leg faults), not hide.
WITH sale_leg AS (
    SELECT sale_id, store_id, sku, sale_date, qty_sold, unit_price, pos_batch_id
    FROM pos_sales
    WHERE void_flag = FALSE   -- voided sales never should've hit COGS in the first place
),
invoice_leg AS (
    SELECT invoice_id, sku, invoice_date, qty_billed, unit_cost, gl_batch_ref
    FROM supplier_invoices
),
gl_leg AS (
    SELECT gl_entry_id, period, account_code, debit_amt, source_ref, batch_ref
    FROM gl_extract
    WHERE account_code = '5000'  -- COGS account, hardcoded for now, fine since this is our only COGS code today
)
SELECT
    s.sale_id,
    i.invoice_id,
    g.gl_entry_id,
    s.qty_sold,
    i.qty_billed,
    -- rounding to 2dp before comparing, otherwise decimal drift on old
    -- records throws false positives that aren't real faults
    ROUND(i.unit_cost * i.qty_billed, 2) AS invoice_ext,
    ROUND(g.debit_amt, 2) AS gl_ext,
    CASE
        WHEN i.invoice_id IS NULL THEN 'missing_invoice_leg'
        WHEN g.gl_entry_id IS NULL THEN 'missing_gl_leg'
        WHEN ABS(ROUND(i.unit_cost * i.qty_billed, 2) - ROUND(g.debit_amt, 2)) > 0.01
            THEN 'amount_mismatch'
        ELSE 'matched'
    END AS match_status
FROM sale_leg s
LEFT JOIN invoice_leg i
    ON s.sku = i.sku
    AND i.invoice_date BETWEEN s.sale_date AND s.sale_date + INTERVAL 15 DAY
LEFT JOIN gl_leg g
    ON g.source_ref = i.invoice_id OR g.batch_ref = i.gl_batch_ref;
```

### 3.2 Aging — 30/60/90

Open exceptions age off `fault_detected_date` (the day the mart first flagged
it, not the underlying transaction date — those can be very different for
cut-off faults specifically).

| Bucket   | Days open | Treatment                              |
|----------|-----------|-----------------------------------------|
| Current  | 0–30      | Normal triage queue                     |
| 31–60    | 31–60     | Flagged for supervisor visibility        |
| 61–90    | 61–90     | Escalation required, weekly check-in     |
| 90+      | 90+       | Write-off review / finance sign-off      |

Calendar days, not business days, for v0.3 — simpler to implement and honestly
close enough at our volume. Revisit if aging buckets start disagreeing with
how finance actually treats week+holiday-heavy periods.

### 3.3 Tolerance thresholds

- **Price tolerance:** greater of **2%** or **$5 per unit**, whichever is
  larger — matches the existing AP tolerance banding so this isn't inventing a
  new standard, just automating the one that already exists on paper.
- **Quantity tolerance:** **1 unit**, to absorb rounding/repack differences on
  bulk SKUs. Anything beyond that gets flagged regardless of dollar impact,
  because a qty mismatch usually means something's wrong with the match
  itself, not just a pricing disagreement.

---

## 4. Acceptance Thresholds

Targets are against the seeded 50-fault answer key (section 2), not live
production data — production performance gets re-measured separately once
this is running against a real close.

| Metric                          | Target | Notes |
|----------------------------------|:------:|-------|
| Overall precision                | ≥ 90%  | Some false positives are tolerable — a human clears them fast |
| Overall recall                   | ≥ 95%  | Missing a real fault costs more than a false flag, so recall is weighted higher than precision overall |
| Recall — duplicates              | ≥ 98%  | Deterministic match, should be close to perfect |
| Recall — orphaned refs           | ≥ 95%  | These are the highest-risk category, can't afford to miss them |
| Precision — price-tolerance      | ≥ 85%  | Fuzziest category (legit price changes vs. real errors), some noise expected |
| Precision — cut-off timing       | ≥ 88%  | |

If precision on price-tolerance breaches comes in under 85% in testing, the
fallback isn't tightening the tolerance % — it's adding a secondary check
against the PO amendment log, once we have reliable access to it. Don't want to
just narrow tolerance to hit a number and make it worse for real breaches.

---

## 5. Dashboard Requirements (workflow tool)

This is meant to be embedded in our existing BI layer (Tableau-style: tiles +
drill-down views), not a standalone app — the point is analysts open it as
part of their normal close routine, not as a separate tool they have to
remember exists.

**Summary view (landing tile row):**
- Open exception count, split by fault type
- Aging distribution (30/60/90/90+) as a stacked bar
- Week-over-week trend: new faults raised vs. faults cleared

**Drill-down / worklist view:**
- Filterable table: fault type, aging bucket, status (open / assigned /
  cleared / escalated), assignee
- Row-level detail pane showing the underlying sale/invoice/GL records side by
  side (this is the actual reconciliation view, everything else is just
  routing to get here)
- Row-level actions: assign, add note, clear with reason code, escalate

**Explicitly out of scope for v0.3:**
- Bulk-clear actions (too easy to mis-click on a shared worklist, doing this
  later once there's an undo/audit log for it)
- Automated write-back to GL or supplier systems
- Multi-analyst assignment logic beyond a single `assignee` text field — real
  workload balancing is a v-next problem

---

## 6. Open items / TODO

- [ ] Root-cause the orphaned `gl_batch_ref` cases (2.4) properly instead of
      just flagging them — suspect it's a batch renaming issue on the GL
      export side but haven't confirmed with the systems team yet.
- [ ] `pos_sales.ext_amount` is trusted as-is from source (see 1.1) — should
      probably validate it against `qty_sold * unit_price` at load time
      instead of assuming source math is right. Got burned by this once
      already in a different extract, just haven't circled back.
- [ ] Business-day aging (3.2) if finance pushes back on calendar-day buckets
      during holiday-heavy quarters.
- [ ] Revisit DuckDB decision (Design Notes, section 1) if a second analyst
      ever needs write access to the mart at the same time.
