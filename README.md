# Quotes Scraper

A simple Python script that scrapes quotes and their authors from [quotes.toscrape.com](https://quotes.toscrape.com) — a sandbox site built for practicing web scraping — and saves them to a CSV file.

## How it works

1. **Fetch the page** — `requests.get()` downloads the raw HTML of the site.
2. **Parse the HTML** — `BeautifulSoup` loads the HTML so specific tags can be searched.
3. **Extract quotes** — Each quote lives inside a `<div class="quote">` block:
   - `<span class="text">` → the quote text
   - `<small class="author">` → the author's name
4. **Store & export** — All extracted pairs are loaded into a `pandas` DataFrame and written to `quotes.csv`.

## Requirements

```bash
pip install requests beautifulsoup4 pandas
```

## Usage

```bash
python scrape_quotes.py
```

Output:

```
Data saved successfully!
```

This creates a `quotes.csv` file with two columns:

| Quote | Author |
|---|---|
| “The world as we have created it is a process of our thinking...” | Albert Einstein |
| “It is our choices, Harry, that show what we truly are...” | J.K. Rowling |
| ... | ... |

## Limitations / next steps

- This script only scrapes **page 1** of the site. The site paginates results (`/page/2/`, `/page/3/`, ...), so a full scrape would require following the "Next" link until it no longer appears.
- No error handling is included (e.g., checking `response.status_code` before parsing).
- Consider adding a `time.sleep()` delay between requests if extending this to scrape multiple pages, to be polite to the server.

## License

Free to use for learning and practice purposes.
