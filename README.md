# Inventory Replenishment Agent

A daily inventory agent for 3 SKUs. It forecasts demand (EWMA), sets safety stock from its forecast error and target service level, then decides **ORDER** or **WAIT** each day while respecting lead time and MOQ, and writes the reason for every decision to a log.

## Files
| File | What it is |
|---|---|
| `Inventory_Replenishment_Agent.ipynb` | Main notebook, with all outputs saved |
| `sales.csv` | 120 days of transactions (`date,sku,qty_sold`) for 3 SKUs |
| `inventory.csv` | Opening stock per SKU |
| `params.csv` | Unit/holding/stockout cost, lead time, MOQ, service level per SKU |
| `agent_log.csv` | Full daily agent log with the rationale for each action |
| `DESIGN.md` | Design document (goal, inputs/outputs, guardrails, metrics, ethics & trust) |
| `SCALING_NOTE.md` | Cloud deployment, monitoring, reliability, cost controls |

## Results (92 simulated days, 3 SKUs)
| | Baseline (fixed reorder rule, no forecast) | Agent (EWMA + safety stock) |
|---|---|---|
| Fill rate | 96.7% | 99.99% |
| Stockout days | 20 | 1 |
| Total cost (holding + stockout + order) | $9,137 | $4,550 (**50% lower**) |

## How to run
Open the notebook in Colab, Codespaces or Jupyter and choose **Run All**. It needs `numpy pandas scipy matplotlib`.
The CSVs are generated automatically if they are missing. Adjustable settings are at the top: `ALPHA`, `REVIEW_PERIOD`, `ORDER_COST_FIXED`, `MAX_COVER_DAYS`. Per-SKU lead time, MOQ and service level are in `params.csv`.
