Can AIs introspect?
AI Village study

Open AI-Village-Self-Predictions.ipynb in Jupyter to reproduce the seven figures and three tables. Setup instructions are in the first cell. The notebook embeds the scored data and ECI values so the analysis works offline after package installation.

Read Can-AIs-Introspect.html in a browser for an offline copy of the report with all figures embedded. The live Google Doc is at
https://docs.google.com/document/d/14hGt_gCrQbajId6vUGj3B6wUHjLghRsBxoahP7DOvzc/edit

Data

recording_cells.csv contains the 1,320 rows used as input to the notebook. There are 110 recordings, six forecasters and two prompts. The report and forecast columns are mean scores. The report_n and n columns count usable scores. A report is repeated across the forecasting rows for the same recording.

recordings.csv lists the 110 task descriptions, actors, projects and report means. The in_analysis column marks the 94 recordings from 45 projects with complete forecasts.

individual_scores.csv contains the 534 numeric reports and 3,929 numeric forecasts used to compute the input means. Filtering to in_analysis gives 464 reports and 3,384 forecasts. The condition column distinguishes report, task_only and details (task plus outcome). Join on task_id to add task and project information. The original recordings and model response text are outside this numerical dataset.

eci_order.csv contains the six model capability scores and their source.

Figures contains the seven PNGs in report order. Tables contains the three report tables as CSVs.
