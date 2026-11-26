# Etsy Trend Agent

A personal, read-only research tool. It helps me decide which digital products to create for my own Etsy shop.

## What it does
- Searches public active listings through the Etsy Open API v3 (GET /listings/active).
- Reads public shop statistics (GET /shops/{shop_id}).
- Summarizes which product ideas show the most buyer interest, using an AI model.

## What it does not do
- It does not create, edit or delete listings.
- It does not access private buyer or seller data, and it uses no OAuth scopes.
- It does not scrape Etsy web pages. All data comes from the official API.
- Data is used only for my own product research. It is not resold or published.

## Usage
Runs locally on my own computer, a few times per week, within Etsy's rate limits.
