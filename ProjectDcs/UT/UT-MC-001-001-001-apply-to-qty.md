# UT-MC-001-001-001: MoqRuleDTO Apply To Qty

@BABOK Related: UT-MC-001-001-001, UC-MC-001, BR-MC-001, FR-MC-001-001

## Version
1.0.0

## Author
KSF Development Team

## Created
2026-09-04

## Status
Approved

## Unit Test

## UT-MC-001-001-001: MoqRuleDTO Apply To Qty

### Class Under Test
`Ksfraser\FrontAccounting\ManufacturerConsolidation\MoqRuleDTO`

### Method
`applyToQty()`

### Test Case
Verify qty adjustment when below MOQ.

### Test Data
```php
moq = 50.0
suggested_qty = 25.0
```

### Expected Result
- Adjusted qty = 50.0 (MOQ applied)

### Related FR
FR-MC-001-001

## Relationships

**Parent:** `ksf_FA_ManufacturerConsolidation/ProjectDcs/UC/UC-MC-001-consolidate-orders.md`
**Requirements covered:** BR-MC-001, FR-MC-001-001
**Tests:** _none_
