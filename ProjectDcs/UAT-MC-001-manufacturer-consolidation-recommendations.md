# UAT-MC-001 — Stock turnover metrics
@BABOK Related: UAT-MC-001, UC-MC-001, BR-MC-001, FR-MC-001-001, FR-MC-001-002
Status: Draft — not executed
Module: ksf_FA_ManufacturerConsolidation
Environment: FA 2.4.19 + ksf_FA_ManufacturerConsolidation, MySQL
## Use Cases
- `ksf_FA_ManufacturerConsolidation/ProjectDcs/UC/UC-MC-001-consolidate-orders.md`
## Test Cases
### UAT-MC-001-001-days-of-inventory
**Given** stock moves history,
**When** nightly_recalc runs,
**Then** days of inventory (QOH / ADC) is stored per item.
### UAT-MC-001-002-consumption-trends
**Given** moving consumption,
**When** metrics are recalculated,
**Then** consumption trends (rising/falling/stable) are detected per item.
## Relationships
**Parent:** `ksf_FA_ManufacturerConsolidation/ProjectDcs/UC/UC-MC-001-consolidate-orders.md`
**Requirements covered:** BR-MC-001, FR-MC-001-001, FR-MC-001-002
**Tests:** _none_
