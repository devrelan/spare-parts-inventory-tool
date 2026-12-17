# Spare-Parts Inventory Decision Tool

🚧 **Work in progress**

**Business question:** Which forecasting method and safety stock should each spare part get, and what does a higher service level cost?

**Why this project:** My master's thesis (SKEMA Business School) studied qualitatively how AI-driven predictive analytics can improve automotive spare-parts inventory. This project adds the missing quantitative test on real data.

**Tools:** Excel (Power Query), Power BI

## Data
Monthly sales of car parts, Jan 1998 – Mar 2002 (51 months).
- 2,674 parts in the raw file → 165 removed (missing months) → 2,509 complete
- 1,559 parts sold in at least 6 of the 39 training months
- 100 parts selected by systematic sampling (every 15th qualifying part, T486–T2596)
- Unit costs are synthetic (₹200–15,000), as the dataset has no prices

Source: Godahewa, R., Bergmeir, C., Webb, G., Hyndman, R.J., & Montero-Manso, P. (2020). Car Parts Dataset (with Missing Values). Zenodo. doi:10.5281/zenodo.4656022

## Key findings so far
- **Demand pattern:** 81% of parts are intermittent and 19% lumpy; none sell regularly.
- **Forecasting:** demand fell 27% in the test year (Apr 2001 – Mar 2002), and every method over-forecast. Croston-type methods over-forecast most because of their long memory, a sign of parts ageing toward obsolescence.
- **Measuring accuracy:** MAD favoured the moving average partly because it rewards forecasting zero on intermittent demand. RMSE gave a more balanced picture, so each part's method is chosen by lowest RMSE.
  
## Dashboard preview
![Demand profile dashboard](images/page1_demand_profile.png)


## Progress
- [x] Phase 0 – Project setup
- [x] Phase 1 – Data preparation (Power Query pipeline, calendar, assumptions, data dictionary)
- [x] Phase 2 – Demand classification (ADI / CV²): 81% intermittent, 19% lumpy, 0% smooth
- [x] Phase 3 – Forecasting methods (MA, SES, Croston, SBA) on 100 parts: demand fell 27% in the test year; all methods over-forecast; best method chosen per part by RMSE (MA 37, SBA 32, SES 25, Croston 6)
- [ ] Phase 4 – Inventory policy (safety stock, reorder point, EOQ)
- [ ] Phase 5 – Service vs cost trade-off and backtest
- [ ] Phase 6 – Action list
- [ ] Phase 7 – Power BI dashboard
- [ ] Phase 8 – Case study

## Files
- `excel/spare_parts_model.xlsx` – data pipeline and model
