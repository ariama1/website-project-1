# Campus Home Explorer

[Open the interactive report](https://ariama1.github.io/website-project-1/)

Explore home sales around 11 US universities. Start with the campus map, narrow the results by budget, bedrooms, sale year, living area or home features, and copy the link to share your selection. Compare two cities independently of the filters.

## Questions the report answers

- [Q1–Q3](https://ariama1.github.io/website-project-1/#q1) compare city prices and show what happens to mean-price rankings when unusually high or low transactions are excluded.
- [Q4–Q6](https://ariama1.github.io/website-project-1/#q4) compare price changes, days to contract and annual property tax burdens across campuses.
- [Q7–Q10](https://ariama1.github.io/website-project-1/#q7) let you choose a bedroom count, price range, city, year and campus budget to investigate affordability, timing and distance.
- [Insights](https://ariama1.github.io/website-project-1/#insights) examines the effect of a high-priced sale in Athens and reflects on working with a coding agent.

## Data and verification

The browser reads [the original CSV](data/college_town_home_sales.csv). It groups cities by city and state, keeps separate listings at shared addresses and calculates time to contract only when both dates exist. The $10,000 to $5,000,000 price range includes both endpoints. Q2 and Q9 use all price levels, and Q3 compares both populations. See the [data description](docs/data_description_sheet.md) for limitations.

To check the calculations, compare the counts and medians against the SQLite copy with the same price bounds. For example, filter Ann Arbor, MI to that range and sort prices. The middle of 3,007 qualifying sales is $572,000. For Q8, set both limits to $400,000 to test inclusive boundaries. For Q10, try a budget below $10,000 to check the empty state.

## How it was built

I used ChatGPT Codex to replace the Part 1 example table, build the interactive report in HTML, CSS and JavaScript, and refine the charts and mobile layout over three design rounds. Python and SQLite provided independent checks. GitHub Actions publishes the static page to GitHub Pages. No build or backend is required.

The report uses Manrope from Google Fonts and simplified [US Atlas](https://github.com/topojson/us-atlas) state boundaries. Campus markers use median coordinates of associated sales.

**Source** — College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Collected March 2026.
