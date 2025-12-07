# scraping-data-from-real-website
Web Scraping Project — Loveread Books

This project scrapes book information from the real website loveread.ec using Python libraries such as Requests, BeautifulSoup, and Pandas.
After extracting the data, we perform data cleaning, data preprocessing, and data visualization to understand patterns in book publishing.

1. Web Scraping
It collects data such as:
Title
Author
Book URL
Publisher
Publication year
ISBN
Number of pages
Circulation
Format
Language
All scraped data is saved into a CSV file.

2. Data Cleaning

After scraping, the dataset is cleaned by:
Handling missing values
Removing duplicates
Standardizing data (e.g., converting numbers to integers)
Fixing inconsistent formatting in columns
Extracting numeric values from text fields (e.g., pages, year)

3. Data Visualization

We create visualizations to explore book trends, such as:
Most common publication years
Most frequent authors
Distribution of number of pages
Most popular publishers
Language distribution
Visualizations made using: Matplotlib

4.Data Saving

All cleaned and processed data is stored in:
loveread_books_data.csv — raw scraped data
cleaned_books_data.csv — cleaned dataset
