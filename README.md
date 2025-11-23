Python notebook:
•	Untitled30.ipynb: Region and shed-level metrics for hotel load modifications; explicit CSV outputs for “input choke change” analytics and group-by distributions.

Python EDA steps (Jupyter):

•	Header cleaning: replaced newlines in columns with spaces for consistent access.
•	Typed conversions for numeric metrics (e.g., “Input choke change”), Region casting with Unknown fallback, and summary CSV exports.
•	Sanity prints for region detection and sample columns post-clean.

Validation with Python
•	Region-level stats for “Input choke change”: computed sums, means, shares; saved CSVs (input_choke_region_stats.csv, input_choke_top_sheds.csv, input_choke_distribution.png).
•	Notebook logs confirm column discovery, coercions, and chart generations (printed “Wrote CSVs…”; “Wrote charts…”).
•	Sanity head() outputs list sheds like Krishnarajipuram, Erode, Raipuram, etc., matching Total summary.

5 Python notebook and outputs
•	Confirmed presence of Region, shed totals, and multiple task columns; generated region-level “Input choke change” totals and share_pct, with top/bottom shed identification (e.g., Kanpur, Vadodara, Itarsi, HWH, etc.).
•	Logged: “Has Region: True,” “Unique regions: ['BAN', 'CHE', 'DEL', 'HYD', 'KOL', 'MUM', 'nan'],” and chart file creation messages, plus CSV writes for governance.
