# Automated Web Ingestion & Multi-Page Data Scraping Pipelines

Reproducible Python web ingestion pipelines built to extract, sanitize, and aggregate structured catalog and feed datasets from public static HTML (`books.toscrape.com`) and dynamic JavaScript-rendered (`quotes.toscrape.com`) scraping sandboxes for deterministic benchmarking.

## Key Capabilities & Engineering Highlights

- **Static & Deep Scraping (`static_book_scraper.py`)**:
  - Handles automated pagination (`li.next > a`) and relative URL resolution via `urllib.parse.urljoin`.
  - Performs multi-level (deep) scraping into individual product pages for category and inventory extraction.
  - Enforces UTF-8 encoding and Regex-based data sanitization (`re.sub`) to clean dirty currency/stock strings.
  - Implements request timeouts, HTTP error handling, and polite rate-limiting.
- **Dynamic JavaScript Scraping (`dynamic_quote_scraper.py`)**:
  - Uses **Playwright** with headless Chromium to scrape client-side rendered (JS) web applications.
  - Implements event-driven waiting (`wait_for_selector`) instead of fixed sleeps for stability and speed.
- **Automated BI Reporting**:
  - Transforms raw extracted records using **Pandas** into multi-sheet Excel workbooks (`Raw_Data` + aggregated `Summary` analytics).

## Production Safeguards & Ingestion Ethics

- **`robots.txt` & Crawl Politeness**: Targets authorized public scraping sandboxes and enforces configurable inter-request delays (`0.2s` polite rate-limiting) with explicit `User-Agent` identification.
- **Timeout & Retry Resilience**: Applies bounded HTTP request timeouts (`10s`) and defensive status verification (`raise_for_status()`) so transient upstream stalls fail safely without corrupting batch exports; easily extensible with exponential backoff (`2^n` jitter).
- **Event-Driven Selector Resilience**: Replaces brittle fixed sleeps in headless Chromium with explicit DOM state waits (`wait_for_selector`) and fallback defaults (`Unknown` / `0`) when optional detail nodes are absent.
- **Deterministic Schema Sanitization**: Enforces UTF-8 encoding and Regex normalization (`re.sub`) to coerce noisy currency/inventory strings into typed numeric columns prior to `OpenPyXL` workbook generation.

## Tech Stack

- **Language**: Python 3
- **Scraping**: `requests`, `BeautifulSoup4`, `Playwright`
- **Data Processing & Export**: `pandas`, `openpyxl`, `re`

## Sample Output Preview

| Title | Category | Price_GBP | Rating | Stock_Qty |
| :--- | :--- | :---: | :---: | :---: |
| A Light in the Attic | Poetry | 51.77 | 3 | 22 |
| Sharp Objects | Mystery | 47.82 | 4 | 20 |
| Sapiens: A Brief History of Humankind | History | 54.23 | 5 | 20 |

## How to Run Locally

```bash
# 1. Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt
playwright install chromium

# 3. Run the scrapers
python static_book_scraper.py
python dynamic_quote_scraper.py
```