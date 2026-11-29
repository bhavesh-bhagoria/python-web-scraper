# python-web-scraper
# Python Web Scraper

## 1. Project Description
This project is a Python-based web scraper that extracts publicly available data from a website and stores the collected information in a CSV file.

## 2. Features
- Extracts publicly available website data.
- Fetches webpage content using HTTP requests.
- Parses HTML using BeautifulSoup.
- Stores extracted data in CSV format.
- Handles basic connection errors.

## 3. Technologies Used
- Python
- Requests
- BeautifulSoup
- CSV

## 4. Project Structure

```text
python-web-scraper/
├── scraper.py
├── requirements.txt
├── output.csv
├── README.md
└── .gitignore
```

## 5. Installation


Clone the repository:

```bash
git clone https://github.com/bhavesh-bhagoria/python-web-scraper.git
cd python-web-scraper
```

Create a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 6. Requirements

Python 3.8 or above.

Dependencies:
- requests
- beautifulsoup4

## 7. How to Run

```bash
python scraper.py
```

The extracted data will be saved in `output.csv`.

## 8. Error Handling
The scraper should handle connection errors, invalid HTTP responses, and missing data.

## 9. Usage Notice
Respect website terms of service, robots.txt guidelines, and applicable laws when scraping data.

## 10. License
MIT License