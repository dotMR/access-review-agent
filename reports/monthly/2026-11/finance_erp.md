# Monthly Operational Flags — Finance ERP — 2026-11

- **Report generated:** 2026-12-01T12:32:26.502496+00:00
- **Asset Owner:** TBD
- **Committed to:** `reports/monthly/2026-11/finance_erp.md`

An informational nudge, not a compliance deadline. Lists every currently open Finding for Finance ERP, any category, including Orphaned.

This report runs a full reconciliation check every month, the same detection logic as any other run. A Finding it catches is still Evidentiary/quarterly, with no SLA of its own; this report does not gate Escalation or change its category's escalation eligibility.

## Open items

| Category | Identity | Access detail | Expected per policy | Open since | Issue |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Dormant ad-hoc access | Dana Whitfield | `admin` access to finance_erp | Role baseline is 'write'; ad-hoc grant unused &gt; 180 consecutive days | 2026-11-01 | [#75](https://github.com/dotMR/access-review-agent/issues/75) |
| Dormant admin-level access | Dana Whitfield | `admin` access to finance_erp | Revoke if unused &gt; 90 consecutive days | 2026-09-13 | [#61](https://github.com/dotMR/access-review-agent/issues/61) |
