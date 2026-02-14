Web Scraping with Scrapy and MongoDB


Project Overview


This repository demonstrates an end-to-end workflow for building reliable web scrapers with Scrapy and persisting structured results in MongoDB. It includes example spiders, item definitions, and a pipeline that validates, cleans, deduplicates, and writes records to MongoDB for analysis or downstream use. The goal is a practical, extensible pattern: crawl → extract → transform → store.

Features


Scalable Scrapy spiders for site crawling.
Item schemas for consistent, typed data.
Pipelines for validation, cleaning, deduplication, and MongoDB persistence.
Configurable MongoDB connection via environment variables.
Minimal, easy-to-extend code to add new spiders or data transforms.
Architecture
Spiders: locate pages and extract raw fields.
Items: define the structured schema for scraped records.
Pipelines: validate/transform items and persist to MongoDB.
Storage: MongoDB collections store documents with source metadata (URL, crawl timestamp) for traceability.

Quickstart
1.Create a Python virtual environment and install dependencies:

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

2.Configure environment variables (see next section).
3.Run a spider:

scrapy crawl <spider_name>

Environment Variables


MONGO_URI — MongoDB connection string (default: mongodb://localhost:27017)
MONGO_DB — Database name to use for storing results (example: scrapy_db)
Set them in your shell or a .env file before running spiders.

Data Model (example)

Map scraped fields to a well-defined item per spider.
Collections typically mirror spider names (e.g., example_spider).
Include source metadata (source URL, crawl timestamp, spider name) for traceability.



Example Pipeline Responsibilities

Validate required fields and types.
Normalize/clean fields (trim strings, parse dates).
Deduplicate items by a unique key (URL, ID).
Insert/update documents in MongoDB with upsert semantics.


Usage & Tips


Respect robots.txt and site terms; set DOWNLOAD_DELAY and concurrency limits.
Use Scrapy middlewares for rotating user agents and proxies if needed.
Add logging and error handling in pipelines for easier debugging.
Use FEED_EXPORT_FIELDS or item definitions for consistent exports.


Contributing


Add new spiders under the spiders package.
Keep item schemas stable; version migrations when schemas change.
Open pull requests with tests or a short test plan for new spiders.


Environment & Run Example
Set environment variables (PowerShell):

$env:MONGO_URI = "mongodb://localhost:27017"
$env:MONGO_DB = "scrapy_db"

Run:
scrapy crawl <spider_name>


