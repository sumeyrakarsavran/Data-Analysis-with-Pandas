# Data Analysis with Pandas

This workspace contains a short hands-on project demonstrating common data analysis workflows using pandas.

**Topics included**
- Pandas basics: reading CSVs, inspecting DataFrames, indexing
- Data cleaning: handling missing values, dtype conversions, renaming
- Data transformation: filtering, sorting, creating new columns
- Merging & joining datasets: `merge`, `concat`, joins between client and purchase data
- Grouping & aggregation: `groupby`, `agg`, pivot tables
- Time-series basics (if present in datasets)
- Visualization: simple plotting with pandas/matplotlib
- I/O and persistence: `read_csv`/`to_csv`, and saving/loading pickles (`df_out.p`)
- Practical examples: client lists, purchase log analysis, customer ID matching

**Files of interest**
- [Data Analysis with Pandas.ipynb](Data%20Analysis%20with%20Pandas.ipynb) — primary notebook with examples
- [client_list.csv](client_list.csv), [client_list_practice.csv](client_list_practice.csv), [client_list.txt](client_list.txt) — sample client datasets
- [purchase_log.csv](purchase_log.csv) — purchase/activity records used for joins and aggregation
- [customer_id_list.csv](customer_id_list.csv) — IDs for matching
- [df_out.csv](df_out.csv), [df_out.p](df_out.p) — example outputs and saved DataFrame pickle

**Requirements**
- Python 3.8+
- pandas
- matplotlib (optional, for plots)

**How to use**
1. Open [Data Analysis with Pandas.ipynb](Data%20Analysis%20with%20Pandas.ipynb) in JupyterLab or VS Code.
2. Install dependencies: `pip install pandas matplotlib`.
3. Run cells to explore reading, cleaning, merging, grouping, and plotting examples.
