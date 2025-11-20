# Web Price Scraper

This repository provides an automated workflow for scraping product prices from **Flipkart**, **Amazon**, and **MagicBricks**, cleaning the resulting data, and saving it to CSV (and optionally a database).

> **Important:** Some websites actively block scraping through automated agents. Always ensure that your scraping activities comply with the target site's terms of service. The code in this repository is provided for educational purposes only.

## Overview

The project contains several Python modules:

- `scrape_flipkart.py` – Functions to scrape product names and prices from Flipkart product pages.
- `scrape_amazon.py` – Functions to scrape product names and prices from Amazon product pages.  
  The approach uses `requests` + `BeautifulSoup` to parse the page and extract price information.  The general technique of using BeautifulSoup for web scraping and exporting to CSV is described in tutorials for scraping Amazon ([Flipkart clone using HTML, CSS, and JavaScript](https://medium.com/%40mauryaishika100/flipkart-clone-using-html-css-and-javascript-ecbd31633be4#:~:text=Scraping%20Amazon%20Product%20Information%20using,details%20in%20a%20CSV%20file)).
- `scrape_magicbricks.py` – Functions to scrape property titles and prices from MagicBricks property pages.  A similar open-source project uses Selenium to scrape MagicBricks ([iamparbonaaa/property-scraping](https://github.com/iamparbonaaa/property-scraping#:~:text=iamparbonaaa%2Fproperty,scraping)), but this repository shows a simple BeautifulSoup approach.
- `clean_data.py` – Utilities to clean and merge the scraped data.  This includes removing currency symbols, converting price strings to numeric values, and combining multiple DataFrames.

You can use these scripts individually or together in a pipeline to collect price data across the three sites, clean it, and export it to a CSV file or load it into a database.

## Getting Started

### Prerequisites

- Python 3.8 or later
- Recommended: virtual environment (e.g., `venv` or `conda`)

### Installation

1. Clone this repository:

   ```bash
   git clone <REPO_URL>
   cd web_price_scraper
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Usage

#### Scrape Flipkart

Provide a list of Flipkart product URLs (each URL should correspond to a single product page), then call `scrape_flipkart_urls`:

```python
from scrape_flipkart import scrape_flipkart_urls

flipkart_urls = [
    "https://www.flipkart.com/apple-iphone-14-pro-max-deep-purple-128-gb/p/itmfac0ab028e1e6",
    # Add more URLs...
]

df_fk = scrape_flipkart_urls(flipkart_urls)
print(df_fk)
df_fk.to_csv("flipkart_prices.csv", index=False)
```

#### Scrape Amazon

Provide a list of Amazon product URLs:

```python
from scrape_amazon import scrape_amazon_urls

amazon_urls = [
    "https://www.amazon.in/dp/B0CHWNMBRS",
    # Add more URLs...
]

df_amz = scrape_amazon_urls(amazon_urls)
print(df_amz)
df_amz.to_csv("amazon_prices.csv", index=False)
```

#### Scrape MagicBricks

Provide a list of MagicBricks property URLs:

```python
from scrape_magicbricks import scrape_magicbricks_urls

magic_urls = [
    "https://www.magicbricks.com/propertyDetails/2-BHK-1200-Sq-ft-Multistorey-Apartment-FOR-Rent-Kaushambi-in-Ghaziabad&id=4d423739353231333931",
    # Add more URLs...
]

df_mb = scrape_magicbricks_urls(magic_urls)
print(df_mb)
df_mb.to_csv("magicbricks_prices.csv", index=False)
```

#### Clean and Combine Data

After scraping one or more sources, you can merge and clean the results:

```python
from clean_data import clean_and_combine

# Suppose df_fk, df_amz, df_mb are DataFrames from the scraper scripts
combined_df = clean_and_combine([df_fk, df_amz, df_mb])
combined_df.to_csv("combined_clean_prices.csv", index=False)
```

The `clean_and_combine` function removes currency symbols and non-numeric characters from price strings and converts them to numeric values for easier analysis.

### Data Cleaning Steps

1. **Fetch raw HTML** – Each scraper uses `requests.get` to download the HTML content of the target page.
2. **Parse with BeautifulSoup** – HTML is parsed with BeautifulSoup to locate title and price elements.  BeautifulSoup is widely used for web scraping tasks and is recommended in many tutorials ([Flipkart clone using HTML, CSS, and JavaScript](https://medium.com/%40mauryaishika100/flipkart-clone-using-html-css-and-javascript-ecbd31633be4#:~:text=Scraping%20Amazon%20Product%20Information%20using,details%20in%20a%20CSV%20file)).
3. **Normalize Data** – Each scraper returns a dictionary with the URL, title, and price (as a string).
4. **Combine** – Use pandas to combine the results into a single DataFrame.
5. **Clean price values** – Use a helper function to remove currency symbols (`₹`, `$`, etc.) and commas.  Convert the cleaned string into a numeric type (float) for further analysis.
6. **Save or persist** – Write the cleaned DataFrame to CSV using `DataFrame.to_csv`.  For database persistence, use pandas' SQL integration (e.g., `to_sql` with `sqlalchemy`).

### Persisting to a Database

If you want to store scraped data in a database instead of CSV, you can use SQLite or another SQL database via SQLAlchemy:

```python
from sqlalchemy import create_engine

engine = create_engine("sqlite:///prices.db")
combined_df.to_sql("prices", con=engine, if_exists="replace", index=False)
```

### Caveats

- The HTML structure of Flipkart, Amazon, and MagicBricks changes frequently, and dynamic content may be loaded via JavaScript.  If the selectors used in the scraper scripts stop working, inspect the page in your browser (right-click → Inspect) and update the CSS selectors accordingly.
- For high-volume scraping, consider adding delays (`time.sleep`), rotating user agents, or using proxies to avoid being blocked.
- Always follow the target site's robots.txt and terms of service.

## Contributing

Feel free to open issues or submit pull requests to improve the scrapers or add support for additional sites.

## License

This project is licensed under the MIT License.
