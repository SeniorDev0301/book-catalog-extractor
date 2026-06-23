# books-to-scrape-web-scraper

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.9.3-blue)
![pandas](https://img.shields.io/badge/pandas-1.2.0%2B-green)
![requests](https://img.shields.io/badge/requests-2.25.1%2B-yellow)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A Python web scraper that collects book data from [Books to Scrape](https://books.toscrape.com/) — a sandbox site designed for practicing scraping. The script crawls the first 10 pages, extracts structured metadata for each book, downloads cover thumbnails, and exports everything to a CSV file.

---

## Features

- Scrapes **title, price, availability, star rating, and product URL** for every book
- Downloads and saves **cover thumbnail images** locally
- Exports all data to a structured **CSV file**
- Covers the first **10 pages** (~200 books) of the catalogue

---

## Project Structure

```
books-to-scrape-web-scraper/
├── scrape_books.py       # Main scraper script
├── requirements.txt      # Python dependencies
├── README.md
├── data_sheet/
│   └── books_data.csv    # Generated output (created on run)
└── images/
    └── *.jpg             # Downloaded thumbnails (created on run)
```

---

## Requirements

- Python 3.8 or higher
- pip

Dependencies (installed via `requirements.txt`):

| Package        | Version  |
|---------------|----------|
| requests       | 2.25.1+  |
| beautifulsoup4 | 4.9.3+   |
| pandas         | 1.2.0+   |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/books-to-scrape-web-scraper.git
cd books-to-scrape-web-scraper
```

### 2. Create and activate a virtual environment

```bash
# macOS / Linux
python -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the scraper

```bash
python scrape_books.py
```

The script will print progress to the console as it processes each page, then save the results when finished.

---

## Output

| Path | Description |
|------|-------------|
| `data_sheet/books_data.csv` | Scraped book records with all fields |
| `images/<Title>.jpg` | Cover thumbnail for each book |

### CSV columns

| Column | Description |
|--------|-------------|
| `Title` | Book title |
| `Price` | Price (£) |
| `Availability` | Stock status |
| `Rating` | Star rating (1–5) |
| `Link` | Direct URL to the book page |
| `Thumbnail URL` | Remote image URL |
| `Thumbnail File Name` | Local path to the saved image |

---

## How It Works

```
Start
  │
  ▼
Initialize URLs + create output directories
  │
  ▼
Loop pages 1 → 10
  │
  ├─ GET page HTML → parse with BeautifulSoup
  │
  ├─ For each book article:
  │     • Extract title, price, availability, rating, link
  │     • Download thumbnail → save to images/
  │     • Append record to list
  │
  ▼
Build DataFrame → export to data_sheet/books_data.csv
  │
  ▼
Done
```

---

## Configuration

To scrape more or fewer pages, edit the range in `scrape_books.py`:

```python
# Default: first 10 pages
for page in range(1, 11):
```

Change `11` to any value up to `51` (the site has 50 pages total).

---

## License

MIT — see [LICENSE](LICENSE) for details.
