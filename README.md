# Video Game Sales: Web Scraping and Analysis

A data science project that scrapes extra game data from SteamSpy, joins it with the Kaggle video game sales dataset, cleans it and answers questions with charts.

## Steps in the notebooks

1. Scrape extra data from related web pages (`requests`, `BeautifulSoup`).
2. Clean and tidy the scraped data and visualize it.
3. Integrate the scraped and main datasets by matching game names.
4. Answer the remaining questions with the combined data and plots.

## Files

| File | What it is |
| --- | --- |
| `video-games-sales.ipynb` | Final notebook |
| `video game sales (1).ipynb` | Earlier version |
| `vgsales.csv` | Kaggle video game sales data |
| `steam.csv` | Scraped Steam data |
| `Group_10_VideoGameSales-Final.docx`, `DATASCIENCEPROJECT_Group10.pptx` | Report and presentation (Group 10) |

## Requirements

Python 3.8 or later, Jupyter, and: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `missingno`, `wordcloud`, `scipy`, `requests`, `beautifulsoup4`.

## Run it

Open `video-games-sales.ipynb` and run the cells in order. The scraping cells need an internet connection, and a website that changed since the project was made can break them. `steam.csv` has the scraped result.

## Author

ZeroMaster9
