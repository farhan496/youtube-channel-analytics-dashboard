# YouTube Channel Analytics Dashboard

Data analysis and an interactive dashboard on **995 top YouTube channels worldwide**, built to explore which channels lead in subscribers, views, and growth, and how performance differs across categories.

**Live dashboard:** [View on Looker https://datastudio.google.com/reporting/55616b1f-d6ef-495d-8849-5e49179fb22d

![Dashboard preview](Screenshot.png)

## Project Overview

This project covers the full analytics workflow: collecting the data, cleaning it with Python, exploring it, and presenting the results in an interactive dashboard.

## Tools Used

- **Python** (Pandas, Matplotlib, Seaborn) for data cleaning and exploratory analysis
- **Google Sheets** as the data source for the dashboard
- **Looker Studio** for the interactive dashboard

## What I Did

1. **Data collection and cleaning:** Loaded data on 995 top YouTube channels, fixed encoding issues in channel names, handled missing values, and rebuilt rankings.
2. **Exploratory data analysis (EDA):** Analysed subscribers, views, video counts, and categories to find audience trends and key performance indicators (KPIs).
3. **Dashboard:** Built an interactive Looker Studio dashboard with:
   - Category and year filters
   - KPI cards for total subscribers and total views
   - Top 10 channels by subscribers
   - Top 10 channels by total views
   - A channel performance leaderboard (rank, channel, category, subscribers, views, videos, subscribers per year)

## Key Insights

- MrBeast leads in subscribers, at about 284M.
- T-Series leads in total views, at about 258.6B.
- Add 2 to 3 more findings from your own analysis here.

## Repository Contents

| File | Description |
|------|-------------|
| `yt_dashboard.ipynb` | Python notebook with data cleaning and EDA |
| `Top Youtubers Dataset.csv` | Unclean dataset |
| `youtube_clean.csv` | Cleaned dataset used for the dashboard |
| `screenshot.png` | Dashboard preview |

## Dataset

Source: [Top 1000 YouTube Channels in the World](https://www.kaggle.com/datasets/mayankanand2701/top-1000-youtube-channels-in-the-world) by Mayank Anand on Kaggle.

## Author

**Farhan Hasan**
MCA Student | Aspiring Data Analyst
[LinkedIn](https://linkedin.com/in/FarhanHasan) | [Portfolio](https://farhaninfo.netlify.app) | Farhanhasan496@gmail.com
