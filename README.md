# PhD Search Engine: Information Retrieval, USI

A search engine for PhD openings. Scrapers collect positions from ETH Zürich, Nature Careers and AcademicPositions; the data is cleaned and indexed in **Apache Solr**; and a **Flask** web app lets you search, filter by location, university and date, and get recommendations based on your search history. Information Retrieval at USI, fall 2024.

**Team:** Matthias Rota and Sofia Qu.
**My part:** I built the scrapers, the cleaning pipeline, the Solr index, the Flask app and the recommender.

## Features
- Full-text search over position titles and descriptions, with results shown in a table
- Filters for location, university and posting date
- Accounts (passwords stored as salted hashes) with personal recommendations from your search history
- Usability evaluated with the System Usability Scale (SUS); see the [report](docs/report.pdf)

## Structure
- `scrapers/`: Selenium and BeautifulSoup scrapers, plus cleaning and location normalisation; raw and cleaned CSVs are in `scrapers/data/`
- `backend/`: Flask app (`app.py`), recommender (`recommender.py`), Solr setup (`solr/solr_setup.py`), templates and static files
- `docs/`: the [project report](docs/report.pdf) and the [presentation](docs/presentation.pptx)

## Run it
```bash
pip install -r requirements.txt
# start Solr locally and create a core named phd_positions, then:
python backend/solr/solr_setup.py   # index the cleaned positions into Solr
flask --app backend/app run         # open http://localhost:5000
```

`Python` · `Apache Solr` · `Flask` · `Selenium` · `BeautifulSoup` · `pandas`
