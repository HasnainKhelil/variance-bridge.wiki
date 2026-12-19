# Variance Bridge

**Why did profit change?** Compare budget and actual CSVs, trace each movement to individual items, and export a reconciliation for review. Run locally on Windows or automate the same calculation with Python.

[Windows installer and checksum](https://github.com/HasnainKhelil/variance-bridge/releases/latest) · [Python package](https://pypi.org/project/variance-bridge/) · [Worked examples](https://github.com/HasnainKhelil/variance-bridge/blob/main/USE_CASES.md) · [Get help](https://github.com/HasnainKhelil/variance-bridge/issues/new/choose)

![Coffee roastery example showing profit rising from 13,600 to 15,670](https://raw.githubusercontent.com/HasnainKhelil/variance-bridge/main/bridge.svg)

[First run](#first-run) · [CSV guide](#csv-guide) · [Read the bridge](#read-the-bridge) · [Review and export](#review-and-export) · [Troubleshooting](#troubleshooting)

## First run

**Windows** — Download the x64 installer and compare its SHA-256 with the published checksum. The installer is unsigned and includes Python. Open **Variance Bridge** and select **Load demo**.

**Python 3.10+** — In a virtual environment, run the following commands. Use a new or empty output folder.

~~~sh
python -m pip install --upgrade variance-bridge
variance-bridge --demo -o roastery
~~~

Launch the desktop interface with `variance-bridge-gui` on a machine with Tk and a graphical display.

### Check the coffee example

| Budget profit | Change | Actual profit |
|---:|---:|---:|
| 13,600 | +2,070 | 15,670 |

The roastery planned to sell 400 Reserve units at 30 each. It sold 550 at the same price. **Why is the Reserve price effect zero?** The extra 4,500 came from selling more units and a different product mix.

- **Volume** adds 40 units at the original 40% share of the 100 extra units sold. At 30 each, that adds 1,200.
- **Mix** adds the remaining 110 units above the revised plan of 440. That adds 3,300 for Reserve. Classic offsets 2,200 of this, leaving a sales mix gain of 1,100.

[Budget CSV](https://github.com/HasnainKhelil/variance-bridge/blob/main/budget.csv) · [Actual CSV](https://github.com/HasnainKhelil/variance-bridge/blob/main/actual.csv) · [Sample report](https://github.com/HasnainKhelil/variance-bridge/blob/main/bridge.md)

## CSV guide

Prepare one UTF-8 file per period. Use the same item names and dimension columns in both files. Here is a small example of one period.

~~~csv
category,item,quantity,rate,output,region
sales,Classic,600,20,,East
sales,Reserve,400,30,,East
material,Arabica,700,6,1000,East
labor,Roasting,200,20,1000,East
~~~

| Field | What to enter |
|---|---|
| category | Sales, material, labor or overhead. Revenue, COGS and payroll map automatically. Map rent to overhead manually. |
| item | A stable identifier such as a SKU or account. Use one row per category, item and shared dimension combination. |
| quantity | Units sold or inputs consumed. Hours are fine for labor. |
| rate | Selling price or cost per unit. Enter nonnegative amounts. The bridge applies the cost sign. |
| output | Production units for cost rows. Leave sales output blank. |
| currency, fx_rate | Optional currency code and reporting units per local unit. Supply rates for both periods when possible. |
| Extra columns | Region, department, entity or another dimension. Use matching headers for reliable comparisons. |

In the desktop app, drop the files on **Budget** and **Actual**. Map unfamiliar headings and categories when prompted. For repeatable command-line runs, use explicit mappings and filters.

~~~sh
variance-bridge budget.csv actual.csv --map rent=overhead --slice region=East --absolute 5000 --percent 5 -o east
~~~

The example assumes both files contain an East region. Omit the slice option for a full report. Use `--json` for automation. Monetary results in JSON use integer cents.

## Read the bridge

Positive movements increase profit. Negative movements reduce it. For example, paying less per labor hour improves profit even when hours are unchanged.

| Driver | Question to investigate |
|---|---|
| Price | Did selling prices or input rates change? |
| Volume | How much changed with sales volume or production output at budget standards? |
| Mix | Did the share of products sold or materials used change? |
| Yield | Did total material usage differ from the standard for actual output? |
| Efficiency | Did labor or overhead usage differ from the allowed quantity? |
| New / Discontinued | Which items entered or left the comparison, including zero-value baselines? |
| FX | How much came from exchange-rate changes at actual local amounts? |

Switch from **Profit** to **Margin** to see percentage-point effects. Margin is unavailable when either period has zero sales. With **Constant Currency** off, the price effect includes exchange-rate movements.

## Review and export

1. Select the reporting slice. Verify that budget profit plus all drivers equals actual profit.
2. Set both materiality thresholds. A comparable item must exceed **both** cutoffs. New and discontinued items are always flagged.
3. Turn on **Show Material Only** to focus the queue. Double-click an item to record an explanation, classification and owner.
4. Export before replacing the inputs or closing the app. Excel and PDF include the full selected slice, even when the queue shows only flagged items.

| File | Where to look |
|---|---|
| bridge.xlsx | **Profit bridge** for totals, **Item detail** for drivers and commentary, **Audit & Metadata** for source hashes, mappings, assumptions and tie-outs. |
| bridge.pdf | Review copy with audit details. |
| bridge.md | Monetary reconciliation for text-based reporting. |

## Troubleshooting

- **Unexpected output fallback** — Missing or inconsistent cost output can trigger the total sales quantity for the file. Check the audit notes. Use `--strict-output` to require consistent explicit values.
- **Multiple local currencies** — Version 0.4.1 checks each slice. An unrelated USD row with a rate of 1 cannot convert EUR and JPY rows. Supply the missing rates or translate the data first. A single period rate is reused only for the same item.
- **An item appears as new and discontinued** — Check spelling and shared dimension values across periods. A changed key can split one business item into two records.
- **A report balances but looks wrong** — Check units, exchange rates, filters and mappings. The arithmetic check alone cannot establish that the inputs are correct.

---

[Contribution guide](https://github.com/HasnainKhelil/variance-bridge/blob/main/CONTRIBUTING.md) · [Test history](https://github.com/HasnainKhelil/variance-bridge/actions/workflows/maintenance.yml) · [Security policy](https://github.com/HasnainKhelil/variance-bridge/security/policy)

Use invented amounts in public bug reports. [Report vulnerabilities privately](https://github.com/HasnainKhelil/variance-bridge/security/advisories/new).