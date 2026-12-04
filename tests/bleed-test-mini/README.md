# Mini bleed test

| | |
| --- | --- |
| Status | ◑ ready to test |
| Purpose | Bleed on a product's own coating, using little of its surface |
| Size | 32.6 × 10.8 mm, one layer (02) |

Left to right: a small start marker; **A** five bars 0.2 / 0.3 / 0.5 / 0.8 / 1.0 mm (thinnest
first); **B** six 1.5 mm segments with gaps 0.2–1.0 mm (narrowest first); **D** six 1 mm segments
stacked with gaps 0.2–1.0 mm (narrowest at the top). Read it as for `tests/bleed-test/`: count the
separate pieces in B and D (6 = all gaps open; 5 = 0.2 closed; 4 = 0.3 closed …).

Not rotated: B's gaps then run across the mug and D's around it, so both scan directions are tested.

## Test burns

| Date | Object | Settings | B count | D count | Thinnest bar | Bleed per edge |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-02 | Olive powder-coated mug (final product) | Fill 8,000 mm/min, 100%, 4 passes, 0.08 mm, weighted | **6** (0.2 mm open, as a thin dark line) | **6** | 0.2 mm marks clearly | **under 0.1 mm**: no compensation needed |
