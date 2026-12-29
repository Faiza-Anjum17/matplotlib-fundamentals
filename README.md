# Matplotlib Fundamentals — AI/ML Internship Task

Clean, modular Python scripts practicing data visualization with Matplotlib, NumPy, and Pandas.

## Topics Covered
1. **Matplotlib Basics**: OOP `fig, ax` interface, `plt.show()`, and exporting figures with `fig.savefig(..., bbox_inches="tight")`.
2. **Core Plot Types**: Line (`plot`), vertical bar (`bar`), horizontal bar (`barh`), scatter (`scatter`), histogram (`hist`), box plot (`boxplot`), and pie chart (`pie`).
3. **Customization & Styling**: Dark botanical/red theme via `rcParams`, titles, axis labels, legends, markers, line styles, grid alpha, figure sizing, and axis limits.
4. **Subplots & Layouts**: Multi-panel `plt.subplots()` grids, shared x-axes, and `constrained_layout=True` to avoid overlapping labels.
5. **Practical EDA**: Plotting directly from Pandas DataFrames and NumPy arrays to inspect distributions, rolling trends, and IQR outliers.

## Repository Structure
- `matplotlib_practice.py` — Theme setup, synthetic dataset generator, styled line plot, 6-plot grid, and pie chart.
- `matplotlib_outliers.py` — `1.5x IQR` outlier detection with a shared-axis trend and 5-day rolling-median delta plot.
- `outputs/` — Generated PNG figures from both scripts.

## Exported Visuals
- `outputs/01_latency_trend.png` — Styled OOP line plot with axis limits and legend.
- `outputs/02_core_plots_grid.png` — Line, bar, horizontal bar, scatter, histogram, and boxplot grid.
- `outputs/03_pie_snapshot.png` — Request time share snapshot.
- `outputs/04_iqr_outliers.png` — Shared-axis latency spikes vs. IQR fence and rolling-median delta.

## How to Run
```bash
pip install matplotlib numpy pandas
python matplotlib_practice.py
python matplotlib_outliers.py
