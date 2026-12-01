# County Rainfall and Planting Advisory

A Python and NumPy data analysis project that cleans manual weather-station rainfall records across five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos) and generates actionable SMS planting-window advisories for farmers.

## How to Run the Notebook

1. Clone this repository and navigate into the project folder:
   ```bash
   git clone https://github.com/<your-username>/plp-da-a2-rainfall-advisory.git
   cd plp-da-a2-rainfall-advisory
   ```
2. Install the required dependency:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `rainfall_analysis.ipynb` in Jupyter Notebook or VS Code, then select **Restart & Run All** to execute all cells and generate `rainfall_summary.csv`.

## Planting Advisory

- **Long-Rains Counties (Nairobi, Nakuru, Kisumu, Mombasa):** Schedule primary planting during the **April–May** window, when consecutive two-month rainfall peaks across all four counties.
- **Short-Rains Focus (Machakos):** Target the **November–December** window (`Nov-Dec`) and promote drought-resilient crops, as Machakos records seven dry months under 50 mm.
- **Data-Quality Caveat:** Machakos's April and September readings were missing and imputed with the valid station mean (`68 mm`), so field teams should confirm April's physical log entry before broadcasting SMS alerts.
