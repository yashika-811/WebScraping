# WebScraping
This project is a Python-based web scraper designed to extract eBay product listing data such as title, price, condition, shipping details, and product links from public eBay search result pages. The scraper is built for educational and data analysis purposes, demonstrating real-world web scraping, data cleaning, and basic statistics.


#Objectives

Scrape structured product data from eBay search pages

Handle pagination to collect larger datasets

Store scraped data in a clean CSV format

Perform basic price analysis on scraped data


#Tools & Technologies

Python

Requests – Send HTTP requests

BeautifulSoup (bs4) – Parse HTML content

Pandas – Data manipulation & CSV export


#Data Source

eBay public search result pages

Example:

https://www.ebay.com/sch/i.html?_nkw=laptop

⚠️ Note:

No login-required pages were scraped

Requests were rate-limited using delays

This project is for learning purposes only

Regex (re) – Data cleaning

Data Extracted

The scraper collects the following fields:

Column	Description
title	Product title
price	Listed price
condition	Product condition
shipping	Shipping information
link	Product URL


#Project Workflow

Accepts a search keyword (e.g., laptop, iphone)

Iterates through multiple result pages

Sends HTTP requests with browser headers

Parses HTML using BeautifulSoup

Filters valid product listings (excludes ads)

Extracts required product attributes

Saves data as a CSV file

Cleans price data and calculates statistics


#How to Run the Project
1️ Clone the Repository
git clone https://github.com/your-username/ebay-web-scraper.git
cd ebay-web-scraper
2️ Install Required Libraries
pip install requests beautifulsoup4 pandas
3️ Run the Scraper
python ebay_scraper.py
🔍 Example Usage
scraper = EbayScraper()
scraper.scrape_ebay(search_query='laptop', pages=2)
scraper.save_to_csv('ebay_laptops.csv')
scraper.get_price_statistics()
Price Analysis Output

#The script calculates:

Average price

Median price

Minimum price

Maximum price

Total valid price entries

#Key Features

Pagination support

Automatic CSV generation

Data cleaning using regex

Price statistics computation

Modular & reusable class-based design

Disclaimer

This project is intended strictly for educational purposes.
Web scraping should always comply with a website’s terms of service and robots.txt policies.

Future Enhancements

Add rating & review count extraction

Support multiple categories automatically

Store data in a database

Add visualization for price trends
Time – Request delay handling
