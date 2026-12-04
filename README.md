# Restaurants by Neighbourhood in Calgary: A Multi-Source Data Acquisition Study

**How do cuisine diversity, price and dietary options (vegan, halal, gluten-free) vary across Calgary's neighbourhoods, and how do they relate to income and transit access?**

No single dataset answers that question, so we built one. We combined **five acquisition methods**: APIs, geospatial data, web scraping, PDF extraction and OCR of menu images. The result links **2,639 Calgary restaurants** to all 313 communities.

Group project for DATA 3463 (Foundations of Data Acquisition), Mount Royal University, Fall 2026.

![Restaurants per 1,000 residents](Person_A/figures/fig1_restaurants_per_1000.png)

## Team and roles

| Role | Person | What they built |
|---|---|---|
| **A**: APIs, geospatial, transform | Peter Haydock | OpenStreetMap Overpass API, Statistics Canada and City of Calgary census APIs, community boundaries, transit stops, community summary, Figure 1 |
| **B**: Web scraping | Ella | Polite scraper (robots.txt, 3 s delay, Playwright for JS sites), price and dietary keyword extraction, validation |
| **C**: PDF menus | Daheem | PDF download, text extraction with pdfplumber, menu item parsing and validation |
| **D**: OCR (4th modality) + integration lead | **Izza Ansar** | OCR pipeline for image-only menus (Tesseract + OpenCV), synthetic OCR test suite, integration of all sources into one table, coverage report, data dictionary, QA notebook |

My own part (Izza, Person D) is in [`Person_D/`](Person_D/). See [Person D in detail](#person-d-ocr-and-integration) below.

## Key findings

- **Restaurant density falls as income rises.** The median is 2.27 restaurants per 1,000 residents in the lowest-income quartile, then 0.82, 0.57 and 0.24 in the next three (Spearman ρ = −0.45). Restaurants cluster downtown: Chinatown has 19 per 1,000, the Downtown Commercial Core 14 and Hillhurst 11.
- **Density follows transit** (ρ = +0.42 with stop density). The median restaurant is only 84 m from a transit stop.
- **Cuisine diversity barely tracks income** (ρ = −0.20).
- **Dietary options show no clear income pattern.**

  | Option | Share of menus offering it, across income quartiles |
  |---|---|
  | Vegan | 18–26% |
  | Gluten-free | 21–33% |
  | Halal | 3–6% |

  All 95% confidence intervals overlap.
- **The chain vs independent "high protein" question is inconclusive.** 3 of 137 independents and 0 of 65 chains make the claim, and the confidence intervals overlap.
- **Caveat:** income and centrality are confounded. Lower-income inner-city communities are also commercial and transit hubs, so we don't claim that income causes density.

| Dietary options by income quartile | Menu data coverage by income quartile |
|---|---|
| ![Dietary options](Person_A/figures/fig2_dietary_by_income_quartile.png) | ![Coverage](Person_D/figures/d_fig_coverage_by_quartile.png) |

## Pipeline

```mermaid
flowchart LR
    OSM[OpenStreetMap<br/>Overpass API] --> A[Person A<br/>master list + communities]
    CEN[StatCan + City of Calgary<br/>census APIs] --> A
    GEO[Boundaries + Transit GTFS] --> A
    A -->|restaurant_id, website| B[Person B<br/>web scraping]
    B -->|PDF links| C[Person C<br/>PDF extraction]
    B -->|pages with no readable prices| D1[Person D<br/>OCR of menu images]
    B --> D2[Person D<br/>integration + QA]
    C --> D2
    D1 --> D2
    D2 -->|D_integrated.csv| A2[Person A<br/>transform + figures]
```

All sources join on one key, the OSM `restaurant_id`, with the 2,639 OSM restaurants as the master list (one row each).

- **Prices:** we take them from the highest-priority source that has priced dishes: HTML first, then PDF, then OCR. Every source uses the same price rule.
- **Dietary flags:** a flag is True if any source says so. It is False only if a menu was actually read and none says so. It is left blank when there is no menu.
- **Provenance:** every row records which sources it came from.

## Person D: OCR and integration

Many small restaurants post their menus as pictures, which neither HTML parsing nor PDF text extraction can read. OCR was not covered in class; I learned it for this project.

- **Preprocessing (OpenCV):**
  - convert to greyscale
  - upscale small images to about 1,600 px wide
  - invert light-on-dark text
  - straighten small rotations
- **Recognition (Tesseract via pytesseract):** two page modes on two image variants. The run with the highest mean word confidence is kept.
- **Repairs:** OCR price slips such as `S12.95`, `$ 12 . 95` and `12,95` are fixed. Two-column menus are split after each price, which raised two-column recall from 45% to 80%.
- **Same rules as HTML and PDF:** OCR text goes through the team's shared `extractors.py` and `keywords.py`, so prices and flags are defined identically across sources.
- **Synthetic test suite:** 18 generated menus covering 9 hard layouts (dark background, rotation, noise, low resolution, two columns, dot leaders and others).
  - 98% dish recall and 98% precision
  - 100% correct dietary flags
  - This is an upper bound, because the test menus use clean fonts.
- **Real menus:** OCR added 18 restaurants with menu data that no other method reached, 11 of them with prices.
- **Real-menu accuracy problem:** in a hand check of 3 restaurants, none of the median prices were within 10% (mean error $5.82). So the recommendation is to use OCR for dietary flags, not prices, until accuracy improves.
- **Integration:**
  - Merged Person A's master list with the scraped, PDF and OCR menus into `outputs/D_integrated.csv`.
  - Checked join integrity: no duplicate IDs, and 100% agreement on name, chain flag and community.
  - Wrote the coverage reports and the data dictionary.
  - [`D_integration_and_QA.ipynb`](Person_D/D_integration_and_QA.ipynb) has the evidence.

![Synthetic OCR test](Person_D/figures/d_fig_synthetic_ocr.png)

## Repository structure

```
Person_A/   APIs, geospatial joins, transform, choropleths   (code/ run a1 -> a6, handoff/SCHEMA.md = team data contract)
Person_B/   menu_scraper/: sampling, robots check, scraper, extraction, validation, tests
Person_C/   PDF download, text extraction, menu item cleaning and validation
Person_D/   OCR pipeline (d0 -> d4), integration (d5), QA notebook, coverage outputs
```

Each folder has its own README with the run order. Raw API and open-data downloads (`Person_A/data/raw/`, about 33 MB) are not included; the Person A scripts download them again when run. The final dataset is `Person_A/outputs/restaurants_transformed.csv` (2,639 rows, 41 fields), described in `Person_D/outputs/data_dictionary.csv`.

## Data sources and licences

| Source | Used for | Licence |
|---|---|---|
| OpenStreetMap via Overpass API (retrieved Oct 8, 2026) | Restaurants, cuisine, chains, websites | ODbL 1.0 (© OpenStreetMap contributors) |
| Statistics Canada 2021 Census Profile API + DA boundaries | Income and population | Statistics Canada Open Licence |
| City of Calgary Open Data: community boundaries, census by community, Transit GTFS, business licences | Communities, population, transit stops, OSM completeness check | Open Government Licence – City of Calgary |
| Restaurant websites, PDF and image menus | Prices, dietary and protein keywords | Public pages; robots.txt respected |

**Ethics:**
- No personal data was collected.
- Every scrape, PDF and image download respected robots.txt, used a 3-second delay and an honest user agent, and fetched each file once.
- Platform sites (Facebook, Instagram, Yelp, delivery apps) were skipped.
- Menu text and images belong to the restaurants. We extracted only facts (dish names, prices, dietary keywords). Raw HTML pages, menu images and extracted menu text are **not** included in this repository.

**Licence of the dataset:** the integrated dataset is derived from OpenStreetMap, so it is shared under the **Open Database License (ODbL 1.0)**, with attribution to OpenStreetMap contributors, Statistics Canada and the City of Calgary.

## Limitations

- **Menu coverage:** menu data covers 202 of 2,639 restaurants (8%). Price and dietary results describe the scraped sample, not all of Calgary.
- **OpenStreetMap gaps:** OSM undercounts restaurants. Only 37% of City restaurant licences match an OSM place, so densities are lower bounds.
- **Mismatched dates:** census data is from 2021, restaurants from October 2026 and menus from November 2026.
- **"High protein" is not nutrition:** it is a marketing claim, not verified nutrition.

---
Built with Python · pandas · GeoPandas · requests · BeautifulSoup · Playwright · pdfplumber · Tesseract · OpenCV · matplotlib
