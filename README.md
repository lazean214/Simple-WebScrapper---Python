# Simple-WebScrapper---Python

A small Python demonstration of scraping hotel reviews from TripAdvisor. `TripAdvisorHotelReviewScrapper.py` requests a hotel review page, parses it with BeautifulSoup, follows each review's permalink, and extracts the reviewer name, avatar, location, rating, date, review subject and comment. It writes the results to a text file named after the hotel and prints the elapsed processing time.

## Requirements

- Python 2 — the script uses `reload(sys)` and `sys.setdefaultencoding('utf-8')`
- `requests` (`pip install requests`)
- `beautifulsoup4` (`pip install beautifulsoup4`)

## Usage

```
python TripAdvisorHotelReviewScrapper.py
```

Each scraped review is printed and written as a JSON array of the form:

```
["review", {"user": ..., "avatar": ..., "location": ..., "ratings": ..., "date": ..., "subject": ..., "comment": ...}]
```

Records are accumulated into `<hotel name>.txt` in the working directory.

## Note

This is a learning/demo script with a hard-coded target page and CSS selectors. Site markup and anti-bot policies change over time, so the URL and selectors may need updating. Respect the target site's terms of service and `robots.txt` when scraping.

## Links

- Repository: https://github.com/lazean214/Simple-WebScrapper---Python
