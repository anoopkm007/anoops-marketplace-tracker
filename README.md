# OrbitOps Marketplace Control Tower

A dependency-free local MVP for managing a multi-marketplace catalog across Amazon, Flipkart, Myntra, and Meesho. The current dataset is a DaMENSCH-inspired demonstration based on publicly visible product families and indicative public prices.

> **Demo disclaimer:** This project is not affiliated with or endorsed by DaMENSCH. Sales, inventory, costs, fees, margins, competitor movements, marketplace mappings, and operational issues are fictional illustrative data—not private or official DaMENSCH business information.

## Included

- Operations dashboard with channel sales and action queue
- Generated master catalog with 1,000 SKUs
- Channel-SKU mapping and channel health views
- Search, filtering, selection, pagination, CSV export, and CSV import validation
- Cross-channel price comparison and bulk price-change approval workflow
- Listing-health issue centre with severity filters and resolution actions
- Competitor-monitoring interface with realistic mock movements
- Minimum-margin and pricing guardrails
- Channel-level P&L and SKU-level contribution profitability
- Browser local-storage persistence for catalog selections and issue resolution

## Run locally

Open `index.html` in a modern browser. No installation or build step is required.

For the most reliable local-file behavior, serve the directory with any static HTTP server if one is available. The application itself has no package dependencies.

## CSV format

Use **Export CSV** in the catalog to download the supported schema. The important columns are:

```text
master_sku, product_name, category, cost, stock,
amazon_sku, amazon_price,
flipkart_sku, flipkart_price,
myntra_sku, myntra_price,
meesho_sku, meesho_price
```

## Data and integration status

All marketplace data is currently illustrative. Live marketplace API connectors, authentication, background synchronization, competitor data providers, and a server-side database are intentionally left for the integration phase. The user interface and common data model are designed around those future connectors.

## Reset demo data

In the browser developer console:

```js
localStorage.removeItem("orbitops_catalog_v2");
localStorage.removeItem("orbitops_issues_v2");
location.reload();
```

