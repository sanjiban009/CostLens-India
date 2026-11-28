# Data dictionary and calculations

All records are synthetic and denominated in INR where monetary. The browser reads data/source-data.js. The CSVs and workbook are Excel-friendly views of that same demo snapshot.

## Monthly cost ledger

One row per fiscal year, month, plant and cost category. There are 252 rows across Apr–Oct 2025 and Apr–Oct 2026, with three plants and six cost categories.

| Fields | Meaning |
| --- | --- |
| Fiscal year, Month start | Indian fiscal year beginning in April, and the first day of the month |
| Plant, Cost category | Manufacturing site and spend grouping |
| Planned pairs, Actual pairs | Monthly production volumes. These repeat on each category row. Count output once per plant-month. |
| Budget INR lakh, Variable share | Original planned spend and the proportion that flexes with production |
| Flex budget INR lakh | Budget × (1 − variable share + variable share × actual pairs ÷ planned pairs) |
| Actual INR lakh | Simulated booked cost |
| Variance INR lakh | Actual minus flex budget. Positive values indicate overspend. |

The budget bridge reconciles original budget plus volume effect (flex minus original) plus cost performance effect (actual minus flex) to actual spend. Cost per pair divides actual spend in rupees by distinct plant-month production volume. Prior-year variance rates use the same included months and filters.

## Savings initiatives

One row per proposed initiative, with nine rows in the demo. Each record includes its plant, cost category and owner.

| Fields | Meaning |
| --- | --- |
| Targetable annual spend INR lakh | Annual spend within the initiative’s control |
| Target reduction | Fraction of the targetable spend removed at full target achievement |
| One-time cost INR lakh | Upfront implementation cost |
| Months to benefit | Delay after approval before recurring benefits start |
| Seed status | Demo starting stage. Browser edits do not change the source files. |
| Next action, How to implement, Validation evidence | Owner’s immediate task, implementation approach and evidence to verify |
| Conservative, Base, Full target net | Calculated in the workbook using the corresponding scenario capture assumption |

Annual run rate = targetable annual spend × target reduction × capture. First-year net = run rate × (12 − months to benefit) ÷ 12 − one-time cost. Simple payback in months = months to benefit + 12 × one-time cost ÷ annual run rate. Estimates assume full monthly benefits after the delay, with no taxes, discounting or financing effects.

## Scenarios

The displayed capture rates are 60%, 80%, and 100%. They adjust the prospective opportunities. Plant and cost-category filters apply to both spending and opportunities, while the reporting period filters historical spending only.
