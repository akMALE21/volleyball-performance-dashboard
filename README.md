# Volleyball Performance Dashboard

## Overview
This repository contains a **Volleyball Performance Dashboard** created using **Tableau Public**. The dashboard provides insights into global volleyball matches, teams, leagues, and stadiums based on historical data from 2013 to 2023.

You can **view the interactive dashboard online** here:  
[Open Volleyball Performance Dashboard](https://public.tableau.com/views/InteractiveVolleyballDashboard/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

The dashboard allows users to explore:

- Team performance (Top N teams by Wins, Losses, Total Matches, Win %)  
- Match trends and set score distribution  
- Head-to-head results between teams  
- Geographic distribution of teams and matches  
- Key performance indicators (KPI Cards) such as Total Matches, Total Leagues, Total Teams, and Win Rate  

---

## Data Source
The raw data used for this project was sourced from Kaggle:  

[World Volleyball Data – Players, Teams, and More](https://www.kaggle.com/datasets/arianghasemi/world-volleyball-data-players-teams-and-more)  

From the raw dataset, the following CSVs were created:

1. **country_dim.csv** – Contains country details (`country_key`, `country_code`, `country_name`).  
2. **stadium_dim.csv** – Contains stadium details (`stadium_key`, `stadium_id`, `stadium_name`, `country_code`, `town`, `opening_year`, `capacity`).  
3. **team_dim.csv** – Contains team details (`team_key`, `team_id`, `team_name`, `country_code`, `town`, `founded`, `n_matches`, `n_tournaments`).  
4. **fact_volleyball_matches.csv** – Contains match facts (`match_id`, `match_name`, `match_date`, `league`, `first_team_id`, `second_team_id`, `n_set_team1`, `n_set_team2`).  

The data was cleaned, transformed, and joined appropriately to be ready for dashboard visualization in Tableau Public.

---

## Dashboard Features

### Sheet 1 – KPI Cards
- Displays key metrics: Total Matches, Total Leagues, Total Teams, Win Rate  
- Interactive with date filters (2013–2023)

### Sheet 2 – Team Performance
- Top N teams based on Wins, Losses, or Total Matches 
- Parameter controls for Metric Selector and Top N  
- Filter for minimum matches to avoid noise from teams with very few matches  

### Sheet 3 – Match Trend
- Shows match results over time by team or league  
- Filterable by team, league, and date  

### Sheet 4 – Head-to-Head Analysis
- Shows win counts for selected team pairs  
- Filterable by teams and date   

### Sheet 5 – Stadium Map
- Filled map showing stadium locations and match counts per stadium  
- Filterable by league and date  

### Sheet 6 – League Overview
- League-level match summaries

---

## How to Use
1. Download the CSV files from this repository.  
2. Open **Tableau Public** and connect to the CSV files.  
3. The dashboard has been pre-built with the sheets listed above.  
4. Use the filters and parameter controls to explore data by **Team**, **League**, or **Date Range**.  

---

## Preview

![Volleyball Dashboard Screenshot](https://public.tableau.com/static/images/In/InteractiveVolleyballDashboard/Dashboard1/1_rss.png)

[Open the interactive dashboard on Tableau Public](https://public.tableau.com/views/InteractiveVolleyballDashboard/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## Technology
- **Data Processing:** CSV extraction and transformation using Python (pandas)
- **Visualization:** Tableau Public  
- **Dashboard Theme:** Blue-teal palette, with emphasis on readability and interactive exploration  

