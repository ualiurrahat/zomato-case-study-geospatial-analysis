# Zomato Restaurant Analytics: Geospatial and Text Analysis Case Study

An end-to-end data analysis of 51,717 Zomato restaurant listings in Bengaluru: data cleaning, rating analysis,
review text mining, geocoding, and interactive cuisine heatmaps, built in Python.

## Business Questions

1. Do restaurants that accept online orders get better ratings?
2. What do customers talk about in their reviews?
3. Where are restaurants of a given cuisine concentrated across the city?

## Key Findings

- **Online ordering is common and mildly linked to higher ratings.** About 65% of rated restaurants accept online orders. They average 3.72 vs 3.66 without, a small association, not proof of cause.
- **Customers care about food quality and value.** Reviews of Quick Bites restaurants are dominated by "food", "good" and "taste", and the top word pairs include "value money", "pocket friendly" and "must try".
- **North Indian is the most common cuisine** (21,085 restaurants, 40.8% of mapped restaurants), followed by Chinese and South Indian.
- **BTM is the busiest neighborhood** for every top cuisine, but it is not where each cuisine is most concentrated. By share of local restaurants, South Indian peaks in Majestic (56.8% vs 16.7% citywide), North Indian on Hosur Road (71.6% vs 40.8%) and Chinese in Yeshwantpur (54.6% vs 30.1%).

## Visuals

### Summary Dashboard

![Summary dashboard](visuals/10_summary_dashboard.png)

### North Indian Restaurant Heatmap

![North Indian heatmap](visuals/09_north_indian_heatmap.png)

The interactive version is saved as `visuals/09_north_indian_heatmap.html`. Download it and open it in a browser.
Maps for other cuisines are in the same folder.

## Approach

1. **Data loading:** read the 575 MB SQLite database into pandas.
2. **Data cleaning:** fixed the rating and cost columns, handled missing values, and removed unneeded columns.
3. **Online order vs. rating:** compared averages, distributions and rating bands.
4. **Text analysis:** tokenized Quick Bites reviews with NLTK and counted the most frequent words, word pairs and word triples.
5. **Geocoding:** converted 93 neighborhood names to coordinates (cached, validated, and corrected where needed).
6. **Heatmaps:** built interactive Folium maps, then wrapped them in a reusable function that works for any cuisine.

## Tech Stack

Python 3.13, pandas, NumPy, SQLite, NLTK, Matplotlib, Seaborn, geopy, Folium, JupyterLab

## Project Structure

```
zomato-case-study-geospatial-analysis/
├── data/
│   ├── raw/          (place zomato_rawdata.sqlite here; not included)
│   └── processed/    (geocoded locations)
├── notebooks/        (01_zomato_restaurant_analytics.ipynb)
├── visuals/          (charts and interactive maps)
├── requirements.txt
└── README.md
```

## Dataset

The analysis uses the Zomato Bengaluru restaurants dataset (51,717 listings, 18 columns), following the case study
from Shan Singh's Udemy course. The raw SQLite file (575 MB) is too large for GitHub, so it is not included in
this repository.

## How to Run

```bash
git clone https://github.com/ualiurrahat/zomato-case-study-geospatial-analysis.git
cd zomato-case-study-geospatial-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Place `zomato_rawdata.sqlite` in `data/raw/`, then run `jupyter lab` and open the notebook.

## Limitations

- Locations are neighborhood-level, not exact addresses.
- Text analysis uses a random 5,000-restaurant sample of Quick Bites and counts words rather than measuring sentiment.
- About 19% of restaurants have no rating and were left out of the rating analysis.
- The findings show associations, not causes.

## Next Steps

- Add sentiment analysis to the reviews.
- Build an interactive dashboard in Streamlit or Power BI.

## Author

**Md. Ualiur Rahman Rahat**
GitHub: [ualiurrahat](https://github.com/ualiurrahat)
