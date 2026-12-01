# Data access

The original CSMAR daily domestic futures trading workbooks are not included. Obtain authorized copies through a licensed CSMAR source or an institution that provides access. Do not redistribute restricted data.

Place the original files here:

- `FUT_Fdt.xlsx`
- `FUT_Fdt1.xlsx`
- `FUT_Fdt2.xlsx`

The notebook expects the original Excel header in row 1 and skips rows 2 and 3 (description and unit rows). Required columns:

| Column | Meaning |
| --- | --- |
| Trddt | Trading date |
| Agmtcd | Contract code |
| Trdvar_en | Instrument name (PVC) |
| Fdt001 | Exchange code |
| Fdt002 | Delivery/prompt date |
| Fdt007 | Settlement price |
| Fdt010 | Trading volume |
| Fdt011 | Open interest |

Preserve the original observations and workbook order to reproduce the reported experiment. The original input contains multiple instruments; the analysis filters PVC futures. Exact results cannot be reproduced from this repository alone. The sample dates in the notebook are market observation dates, not assignment deadlines.
