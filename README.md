![Summer Blouse Diagnostics Dashboard](dashboard.png)

# Summer Blouse Performance and Pricing Diagnostics (ZARA)

## Question
Why did blouses sell worse in summer?

## Data
660 ZARA products, 2018 to 2022: category, season, price, units sold, stock-outs, ratings.

## What the dashboard shows
1. Yearly blouse sales trend
2. Seasonal sales breakdown by category
3. Summer pricing diagnostics
4. Summer stock diagnostics

## Findings
- Average units sold per blouse fell from 320 in spring to 267 in summer.
- In summer, jeans (313 per item) and skirts (301) outsold blouses per item.
- The highest-priced summer item was a blouse at $149.88, but on average skirts ($92.62) and shirts ($90.02) cost more than blouses ($83.06).
- Summer blouses ran out of stock most often: 4.25 times per item on average.

## Data fix
The Excel file first used in Tableau had the wrong category for 584 of the 660 products. This dashboard now uses the categories from the CSV in this repo.

## My role
Data Cleaning, brainstorming on which parameters are to be used, created all four views (with my team)

## Tools
Tableau

Open `zara-summer-blouse-dashboard.twbx` in Tableau Public (free) to explore the dashboard.
