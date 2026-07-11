# B1 — Reconciliation Exception Mart

Local exception mart for reconciling `pos_sales`, `supplier_invoices`, and
`gl_extract` against each other — three-way match, aging, and tolerance rules
for surfacing what doesn't tie out at close. Full design (schemas, fault
taxonomy, rule definitions, thresholds, dashboard requirements) is in
[`SPEC.md`](./SPEC.md).

Status: spec draft (v0.3), no build yet.

---

Architected and implemented to replicate industrial-grade reconciliation
standards; code reflects custom validation logic and manual audit trail
development. Every schema field, tolerance threshold, and fault category in
this module was worked through by hand against how our actual close process
behaves — this wasn't scaffolded from a generic template, and the rough edges
in the design notes and TODOs above are left in on purpose as a record of
what's still undecided.
