# Working with Reddit Data

## Table of contents

- [Working with Reddit Data](#working-with-reddit-data)
  - [Table of contents](#table-of-contents)
  - [About](#about)
  - [Reddit Data](#reddit-data)
    - [Reddit Scraper Binder Link](#reddit-scraper-binder-link)
    - [Reddit Preprocessing Binder Link](#reddit-preprocessing-binder-link)
  - [Requirements](#requirements)
  - [How to run (quick)](#how-to-run-quick)

## About

Resources on Reddit data for research.

## Reddit Data

You will need to install PRAW.

### Reddit Scraper Binder Link

Click the button to open an editable version of the Reddit scraping demo. This may take a minute to start. You won't be able to run this without generating your own Reddit API keys. We recommend creating a separate Reddit account for API keys.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/UKDataServiceOpen/working-with-twitter-data/HEAD?urlpath=%2Fdoc%2Ftree%2FReddit-Scrape-Demo.ipynb)

### Reddit Preprocessing Binder Link

This notebook outlines exploration of Reddit data, tidying, basic graph plotting and wordcloud generation.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/UKDataServiceOpen/working-with-twitter-data/HEAD?urlpath=%2Fdoc%2Ftree%2FRedditPreprocessing.ipynb)

## Requirements

- Python 3.8+
- PRAW (Python Reddit API Wrapper)
- Jupyter / JupyterLab for notebooks
- Install dependencies via requirements.txt or environment.yml

## How to run (quick)

1. Create a virtual environment:
   - python3 -m venv .venv
   - source .venv/bin/activate
2. Install dependencies:
   - pip install -r requirements.txt
   or
   - conda env create -f environment.yml
3. Open notebooks:
   - jupyter lab
   - or use the Binder links above (you must provide Reddit API keys).