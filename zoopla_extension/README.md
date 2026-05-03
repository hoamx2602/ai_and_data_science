# Zoopla Crawler – Chrome Extension

Chrome extension to scrape real estate data from Zoopla directly on the active Chrome profile, avoiding bot detection. Data is stored locally (IndexedDB) and can be exported as a CSV or sent to a backend (PostgreSQL via API).

## Extension Installation

1. Open Chrome, go to **chrome://extensions/**
2. Enable **Developer mode** (top right corner)
3. Click **Load unpacked**
4. Select the **zoopla_extension** folder (the folder containing the `manifest.json` file)

Once installed, the extension icon will appear on the toolbar.

## Usage

### Save a single listing

1. Open Zoopla, go to a property's **details page** (URL format: `zoopla.co.uk/for-sale/details/12345/`).
2. Click the extension icon → click **Crawl this page**.
3. Data is saved to the extension's local storage.

### Crawl multiple listings from a search page

1. Open Zoopla, go to a **search page** (e.g., `zoopla.co.uk/for-sale/property/manchester/`, you can add filters for price, bedrooms, etc.).
2. In the extension popup, configure settings **for the current tab**:
   - **Max records**: 1–5000 (default 500) — collects links from multiple pages until this number is reached, then stops.
   - **Auto-push to backend every X records**: (default 50).
3. Click **Save config** (config applies to this tab; other tabs can have different configs). Then click **Collect links (multi-page)**: the tab will automatically navigate through pages (pn=1, 2, 3...) to gather links. Once done, the link count is displayed and you can click **Crawl pages** to extract data for each listing.  
   **Skip links already in DB:** If a Backend URL is configured, clicking **Crawl pages** will make the extension call an API to check which URLs already exist in the database and only crawl the new ones — this is handy if you lose connection midway; running it again won't duplicate the 700 already-saved records.

**Parallel crawling for multiple cities:** Each tab has its own list of links. Tab A opens city A's search page → **Collect links** → **Crawl pages**. Tab B opens city B's search page → **Collect links** → **Crawl pages**. Both tabs can run crawling simultaneously to speed things up (data is still pushed to the backend together according to the auto-push config).

### View and export data

- **Saved**: number of records currently saved locally.
- **Export CSV**: download a CSV file of all saved data (UTF-8).
- **Push to Backend**: send data to the server (requires configuring a Backend URL in Settings).

### Settings (Backend URL)

Click **Settings (Backend URL)** in the popup → enter the base URL of the backend (without `/api/properties` at the end).  
Example: `http://localhost:8000` if running a local API (see below).

**Workflow:**

1. **Configure Backend** in Settings (Backend URL).
2. In the popup (open when on the Zoopla tab to be crawled): enter **Max records**, **Auto-push to backend every (records)** (e.g., 50) **for this tab**.
3. Click **Save config** → this tab's config is locked (other tabs have their own configs).
4. Click **Collect links (multi-page)** then **Crawl pages**. When the record count reaches the tab's config limit, the extension auto-pushes to the backend.
5. To change config: click **Clear data** → deletes all data and configs for all tabs, unlocking them to be edited.

The extension sends a `POST {backendUrl}/api/properties` request with JSON body:  
`{ "properties": [ { "url", "city", "price", ... }, ... ] }`.

**Check existing URLs:** Before crawling, the extension sends `POST {backendUrl}/api/properties/check-urls` with body `{ "urls": ["...", ...] }`, the backend returns `{ "existing": ["...", ...] }` — the extension will only crawl URLs not in `existing`.

## Running the backend (Zoopla app + API) to save to PostgreSQL

In the **zoopla_crawler_app** folder:

1. Configure `.env` (PostgreSQL) as usual.
2. Run the API (shares the database with the Streamlit app):

   ```bash
   cd zoopla_crawler_app
   pip install -r requirements.txt
   uvicorn app.api:app --reload --port 8000
   ```

3. In the extension, Settings → Backend URL: `http://localhost:8000`.
4. Click **Push to Backend** in the popup → data will be upserted into the `properties` table.

You can run both Streamlit (`streamlit run app/main.py`) and the API (`uvicorn app.api:app --port 8000`) simultaneously to crawl using the extension while viewing/exporting in the app.

## Data fields

Matches the Zoopla app: `url`, `city`, `price`, `address`, `property_type`, `bedrooms`, `bathrooms`, `living_rooms`, `area_sqft`, `description`, `epc_rating`.  
When pushed to the backend, the API will add `created_at` and upsert by `url`.

## Notes

- The extension only works on **www.zoopla.co.uk**.
- Local data (IndexedDB) is stored in the Chrome profile; deleting the extension or site data will wipe it.
- You should crawl at a moderate speed (the extension waits ~2.5s per page before extracting) to avoid being rate-limited by Zoopla.
