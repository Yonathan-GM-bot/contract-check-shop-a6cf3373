# Contract check shop

Made by the TRP2 delivery harness. Desk: **fallback** (a guarded generic desk: a model proposes, code checks every action).

`mold.yaml` is what discovery learned (JSON, valid YAML); each rule cites the question or policy page it came from, and each default says why.

## Rules

- **refund-1** (q:refund-amounts-1): Refund the amount the customer requests, but not more than the amount they actually paid.
- **refund-2** (order:check-change-1): Post every refund in #approvals channel.
- **change-check-change-1** (order:check-change-1): From now on, post every refund in #approvals too.
