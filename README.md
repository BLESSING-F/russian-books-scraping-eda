# Russian books: web scraping and exploratory analysis

I scraped bibliographic data for 10,002 books from a Russian online library, cleaned it with pandas, and explored what kind of books the catalogue contains: when they were published, how long they are and who wrote the most of them.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-web%20scraping-4B8BBE)

## Question

What kind of books does a Russian online library hold? I wanted to know when they were published, how long they are, and which authors and publishers appear most often.

## Data

- **Source:** the public catalogue pages of the online library [loveread.ec](https://loveread.ec), scraped in 2025 (before December 2025).
- **One row is:** one book.
- **File:** [`data/books_metadata.csv`](data/books_metadata.csv), with 10,002 rows and 9 columns (the raw scrape, before cleaning). After cleaning, 8,591 rows and 12 columns are left (3 columns are added: book age, title length, and whether the title contains "upgrade").
- **Columns:** `title`, `author`, `publisher`, `publication_year`, `isbn`, `num_pages`, `circulation` (print run), `format` (paper size), `language`. The values are raw text as shown on the site, e.g. "2006 г", "416 стр.", "7000 экз.".
- **Left out on purpose:** the link to each book's page on the site. The file contains bibliographic facts only, no book text.

## Method

This is a descriptive analysis (exploratory data analysis, EDA): there is no model, because the question is about what the catalogue contains, not about predicting something. I scraped the catalogue, cleaned the data, then summarised it with counts, averages, medians and one correlation, and drew six charts.

### How I scraped it

The scraper walks through the site's 1,667 catalogue pages with Requests and BeautifulSoup, and reads each book's details block. Between requests it waits a random 1–3 seconds and uses a 10-second timeout. The site's `robots.txt` (checked in December 2026) doesn't disallow these pages. The results are saved to a CSV file, and the code only scrapes again if that file is missing.

### Cleaning

1. Strip extra spaces from the text columns.
2. Pull the number out of the year, pages and print-run fields ("416 стр." → 416).
3. Keep only the first ISBN when a book has several.
4. Fill a missing publisher with "unknown".
5. Remove exact duplicate rows.
6. Keep books with a year between 1500 and 2025, fewer than 4,000 pages and a print run under 5 million.

Steps 5 and 6 remove 1,411 rows. Almost all of them (1,409) are rows where the year, page count or print run is missing, because step 6 also drops rows without these values. So the drop is mostly about missing data, not outliers.

## Main result

Most books in the catalogue are recent: 6,120 of the 8,591 cleaned books were published in the 2000s, and 78.5% in 2004 or later. A typical book has 356 pages (the median), and one author, Марина Серова, has 342 books, more than twice as many as anyone else. Longer books aren't newer or older: the correlation between year and page count is −0.058 (0 means no straight-line relationship).

![Books by decade](figures/key_plot.png)
*Number of books by publication decade, after cleaning.*

From the 8,591 books left after cleaning:

| | |
|---|---|
| Books scraped / after cleaning | 10,002 / 8,591 |
| Average / median length | 381.9 / 356 pages |
| Published in the last 20 years (2004 or later) | 78.5% |
| Most books by one author | Марина Серова, 342 books |
| Most common publisher | Эксмо |
| Publication years | 1980–2015; 6,120 of the books are from the 2000s |
| Typical print run (median) | 7,000 copies |
| Correlation between year and page count | −0.058 (no relationship) |

![Top 10 authors](figures/top_authors.png)
*The ten authors with the most books in the catalogue. Марина Серова has more than twice as many as anyone else.*

![Distribution of page counts](figures/page_count_distribution.png)
*60.5% of the books have 300–450 pages; very few have more than 800.*

More charts (page count vs year, print runs, languages) are in [`figures/`](figures/) and in the notebook.

## What I learned

Scraping was the quick part; cleaning took most of the work, because every number came as text, like "416 стр.". I also learned to check what my filters remove: almost all of the 1,411 dropped rows were books with a missing value, not outliers.

## Notebooks

- [`Scraping from real website.ipynb`](Scraping%20from%20real%20website.ipynb) is the original Colab notebook, unchanged, with its saved outputs.
- [`notebooks/books_analysis.ipynb`](notebooks/books_analysis.ipynb) is a cleaned copy that runs locally. It has three changes: it reads `data/books_metadata.csv` (so it never starts scraping), the Colab-only download step is removed, and a heading that said "prices" now says what the cell does. It was re-run on the published data file, so its outputs match the numbers above. Compared with the original, two numbers changed slightly: 8,591 rows after cleaning instead of 8,593, and 120 paper formats instead of 121. Without the link column, 3 pairs of rows become exact duplicates and are removed.

## How to run

```bash
pip install -r requirements.txt jupyterlab
cd notebooks
jupyter lab books_analysis.ipynb      # run all cells
```

Tested by running the whole cleaned notebook from start to finish, with network access blocked, so no request could reach the site. It takes a few seconds. Please don't re-run the scraper against the site.

## Limitations

- **One site, one snapshot.** The data describes this library's catalogue in December 2025, not Russian publishing as a whole. The years stop at 2015, and every book in the catalogue is in Russian, so the language chart has only one bar.
- **Missing values decide who stays.** 1,409 books are dropped because a year, page count or print run is missing. If those books differ from the rest, the averages are biased.
- **Text fields aren't standardised.** Authors and publishers are compared as written, so variants of the same name count separately. The `format` column has 120 different values.
- **Duplicate titles.** Some titles appear more than once (different editions or books with the same name), and these are kept as separate books.

## Author

Solo project by Feruza Shamshimetova. TODO: context

## AI use

TODO: AI use

## License

The code is released under the [MIT License](LICENSE). The data was collected from a public website and is shared for educational purposes; the license doesn't cover it.
