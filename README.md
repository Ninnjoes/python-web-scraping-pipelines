# Automated Web Ingestion & Data Scraping Pipelines

Reproducible Python web ingestion pipelines benchmarking structured extraction, normalization, and BI workbook generation across **static paginated HTML catalogs** and **client-rendered JavaScript feeds**.

> **Public Sandbox Targets (Legal & Reproducible Benchmarks):**
> * **Static Deep-Crawl Pipeline (`static_book_scraper.py`):** Targets [`books.toscrape.com`](http://books.toscrape.com) — a dedicated public scraping sandbox of **1,000 book catalog items across 50 paginated listing pages** plus individual product detail sub-pages.
> * **Dynamic JS Pipeline (`dynamic_quote_scraper.py`):** Targets [`quotes.toscrape.com/js/`](https://quotes.toscrape.com/js/) — a client-side JavaScript-rendered sandbox across **10 paginated views**.

---

## Key Engineering Highlights

1. **Multi-Page & Sub-Page Traversal (`static_book_scraper.py`)**:
   - Automates `li.next > a` pagination, resolves relative URLs via `urllib.parse.urljoin`, and crawls individual product detail pages to extract breadcrumb categories and exact numeric stock availability.
   - Enforces configurable HTTP timeouts, UTF-8 decoding, polite rate-limiting, and Regex currency/inventory sanitization (`re.sub`).
2. **Headless Browser Automation (`dynamic_quote_scraper.py`)**:
   - Drives headless **Playwright (Chromium)** with deterministic DOM readiness waits (`wait_for_selector("div.quote")`) instead of brittle fixed `sleep` delays.
3. **Automated Multi-Sheet BI Export**:
   - Aggregates clean records in **Pandas** and exports multi-sheet **OpenPyXL** Excel workbooks (`Raw_Data` ledger + aggregated category/author summary views).

---

## Production Considerations

When adapting these ingestion patterns from public sandboxes to production data pipelines:
- **`robots.txt` & Terms Compliance:** Prefer official REST APIs or licensed data feeds first; verify `robots.txt` directives, `Crawl-delay`, and explicit `User-Agent` identification before crawling public web endpoints.
- **Retry Budgets & Exponential Backoff:** Wrap HTTP/browser calls in bounded retry policies with jittered exponential backoff on transient `429 Too Many Requests` and `502/503/504` responses, routing permanently failing URLs to a dead-letter quarantine log.
- **Schema Drift & Selector Guards:** Validate extracted batches against typed schemas (e.g., Pydantic / non-null field thresholds) before overwriting downstream data warehouse tables so upstream DOM changes trigger alerts rather than silent `NULL` corruption.
- **Idempotent Checkpointing:** Persist raw HTML/JSON snapshots per crawl partition (`crawl_date`) in Bronze storage so downstream parsing fixes never require re-hitting external servers.

---

## Quickstart

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install chromium

python3 static_book_scraper.py
python3 dynamic_quote_scraper.py
```
