# Design Document: Inventory Replenishment Agent
**Goal.** Keep products in stock for customers (minimize stockouts) while keeping total cost low: holding cost + stockout cost + order cost.

**Inputs (every day, per SKU):** EWMA demand forecast, recent forecast error, on-hand stock, open POs and their arrival dates, backorders, lead time, review period, service level, MOQ, unit / holding / stockout costs.

**Output:** a decision of **ORDER *q* units** or **WAIT**, plus a written rationale.

**Guardrails and business rules**
- **MOQ:** an order is never smaller than `min_order_qty`. If the need is smaller, the agent rounds up and says so in the log
- **Lot sizing:** orders are at least the EOQ (economic order quantity), so the agent batches purchases instead of paying the fixed PO cost every day
- **Lead time:** the agent plans over lead time + review period, and POs only arrive `lead_time_days` after they are placed
- **Service level → safety stock:** `SS = z(service_level) * sigma_forecast_error * sqrt(L + R)`
- **No unrealistic over-ordering:** inventory position after an order is capped at `MAX_COVER_DAYS` days of forecast demand plus safety stock. The agent also never orders when inventory position is already above target
- **Cost trade-off:** it only orders when inventory position falls below target. Ordering earlier would just add holding cost, and ordering later risks stockout cost, which is much higher per unit

**Metrics**
- **Stockouts:** days with unmet demand, and total units short
- **Fill rate:** share of demand shipped on the day it was ordered
- **Total cost:** holding (end-of-day on-hand × holding cost) + stockout (units short × stockout cost) + order (fixed cost per PO)

**Ethics and trust.** Stockouts break customer trust (late or missing orders), and over-ordering wastes working capital. The agent balances both openly: the service level is an explicit, adjustable business choice, and every decision is written to a **daily log** (`agent_log.csv`), so a planner can see *why* it ordered or waited before trusting it with real purchase orders.

**Pipeline**
1. Create / load 3 CSVs: `sales.csv`, `inventory.csv`, `params.csv`
2. Aggregate demand per day per SKU
3. EWMA forecast (compared against a naive "yesterday = today" forecast)
4. Safety stock from forecast error + service level
5. Agent loop: project inventory over lead time + review period, then ORDER (respecting MOQ) or WAIT
6. Simulate receipts after lead time and track stockouts, fill rate and costs
7. Daily agent log with the rationale for each action
8. Evaluate: KPI table, charts, service-level sensitivity, EWMA vs naive
