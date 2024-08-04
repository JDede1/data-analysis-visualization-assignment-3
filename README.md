# INFO 526 — Data Analysis and Visualization  
## Week 4: Assignment 3 — Slugs & Snails Visualization

### Scenario
Biologists conducted surveys of slugs and snails, which are highly dependent on temperature and moisture.  
- They hibernate in winter and aestivate in hot summer months.  
- Surveys were conducted in **Spring (Mar–May)** and **Fall (Sep–Nov)**.  

This assignment answers:  
1. **How do the number of slugs and snails found by biologists change over time?**  
2. **How do the number of slug and snail species found by biologists change over time?**

### Deliverables
- **`INFO526_Assignment3.pdf`** — Final submission (Pretty plot, Illusion plot, captions).  
  - Page 1: Pretty plot (Total Individuals + Species Richness in one figure, with caption).  
  - Page 2: Illusion plot (same structure, with distorted y-axes, with caption).   

- **`INFO526_Assignment3_Week_4.ipynb`** — Jupyter Notebook with code for:  
  - Data cleaning and preprocessing  
  - Aggregation of totals and species richness  
  - Pretty plot creation  
  - Illusion plot creation  
  - Export to final PDF  

- **`Slugs_and_Snails.csv`** — Raw dataset.  
- **`Slugs_and_Snails_Cleaned.csv`** — Cleaned dataset (Spring/Fall only, usable fields).  
- **`panel_data_totals_and_richness.csv`** — Aggregated panel data used for plotting.  
- **`Pretty_Plot_Totals_and_Richness.png`** — Intermediate Pretty plot image.  
- **`Illusion_Plot_Totals_and_Richness.png`** — Intermediate Illusion plot image.  

### Summary of Results
- **Q1 (Abundance):** More slugs and snails were consistently found in **Spring** compared to Fall.  
- **Q2 (Species Richness):** Greater diversity of species was also observed in **Spring** than in Fall.  
- **Conclusion:** Spring is generally the best time of year to find both the highest counts and the widest variety of slugs and snails.  

### Visualization Notes
- **Pretty plot:** Fair representation, consistent y-axes, neutral color scheme.  
- **Illusion plot:** Same data but distorted by truncated and inverted y-axes, exaggerating differences.  
- Demonstrates how visual design choices can change interpretation.  

---

### How to Reproduce
1. Clone this repository:
   ```bash
   git clone <YOUR_REPO_URL>
   cd data-analysis-visualization-3
```

2. Open the notebook in Jupyter:

   ```bash
   jupyter notebook INFO526_Assignment3_Week_4.ipynb
   ```

3. Run all cells to:

   * Clean the raw dataset
   * Create panel data (`panel_data_totals_and_richness.csv`)
   * Generate Pretty and Illusion plots (saved as PNGs)
   * Export the final submission file: `INFO526_Assignment3.pdf`

---
