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

Open `video-games-sales.ipynb` from this folder and run the cells in order. It reads `vgsales.csv` and `steam.csv` from the repository folder and scrapes the SteamSpy front page live, so it needs an internet connection. The notebook writes a `merged_dataset.csv` file when it runs.

## Notes

`video-games-sales.ipynb` runs from top to bottom, and the saved outputs in the notebook come from that run. The scrape depends on the SteamSpy page layout, so a site change can break the scraping cells; `steam.csv` is the saved result.

`video game sales (1).ipynb` is an earlier version. It needs a `video-games.csv` file that is not in this repository.

## What changed

The notebook loaded `vgsales.csv` from a Windows path on the author's computer (`C:\Users\Ahmed\Documents\vgsales.csv`), which failed everywhere else. It now loads the file from the repository folder.

## Author

ZeroMaster9

## License

MIT. See `LICENSE`.
