# Venus Electric — Sales & Liquidity Dashboard

An interactive Power BI report for an electrical tools and lighting retailer with three branches. It answers one question: **where does the money actually come from, and where is it stuck?** Sales, profit and stock sit on one side; credit, collections and cash on the other.

The report is built in Power BI, but the look is a dark app-style layout driven by HTML/CSS inside the canvas, with four rotating insight cards that read out the most important finding on each page.

## Dashboard pages

| Page | What it shows |
|---|---|
| **Home** | Landing page: brand, four entry cards (one per page), a strip of the four headline KPIs |
| **Overview** | Sales trend, branch split, monthly net profit, payment methods, top insight card |
| **Sales analysis** | Quantity, average invoice, gross margin, item Pareto, customer concentration, monthly margin, top items |
| **Inventory** | Stock value, stagnant stock, adjustments, branch split, top stagnant items, top items by stock value |
| **Cash & liquidity** | Collections vs payments by month, monthly expenses, cumulative net flow, what liquidity is made of |

![Home](images/01-home.jpg)
![Overview](images/02-overview.jpg)
![Sales analysis](images/03-sales-analysis.jpg)
![Inventory](images/04-inventory.jpg)
![Cash and liquidity](images/05-cash-liquidity.jpg)

## Key metrics

- **Sales** 3.88M across 5,779 invoices, 96.5K units, average invoice 671
- **Peak month** 1.06M in one month, against a monthly average of 646K
- **Gross margin** 16.7%, and **net profit** 449.1K at an 11.6% net margin after 197.6K of expenses
- **Inventory** 3.10M at cost across 1,240 items, of which 799K (26%) has not sold at all
- **Credit exposure** 80.3% of invoice value is on credit, and one customer alone is 47.7% of gross invoice value
- **Liquidity** 85K available, built from 32K net cash flow plus 38.6K and 14.4K in two wallets

## Tools

Power BI Desktop, Power Query (M), DAX, HTML/CSS content visual, Excel

## Data preparation (Power Query)

1. Cleaned each sheet on its own: dates, times, quantities and prices arrived as text in places, so types were fixed before anything was modelled.
2. Kept two levels of sales: the invoice header table (payment method, paid amount, balance) and the line table (item, quantity, cost, profit). Mixing them would double-count, so they stay separate facts.
3. Built a calendar table with year, month number, Arabic month name and weekday, and used it as the only date dimension.
4. Normalised unit cost against the unit sold. One line was sold in meters while the cost was stored per roll, and another line had the opposite mistake, so a single invoice could carry a cost hundreds of times too high.
5. Removed unused columns and kept item codes, not item names, as the join key: the same item name appears with different spellings across sheets.
6. De-duplicated the items table on the item code to get a clean one-to-many relationship into the stock snapshot.

## Data model

Star schema around the calendar table.

- Facts: sales lines, invoices, expenses, collections, payments, inventory snapshot
- Dimensions: calendar, items, customers
- A separate measures table so the field list stays readable

## Challenges and how I handled them

1. **The same product counted in two units.** One invoice sold a cable in meters while the unit cost was the roll price, so a 100 EGP line carried an 11,400 cost and a negative profit. A second invoice had the mirror mistake. Normalising cost per base unit turned a losing month into a profitable one and changed the whole-period margin. It is the kind of error that never shows up in a total, only in one row.

2. **A profit column that is per unit, not total.** Using it as-is understated the margin by more than half. Multiplying it by quantity gave the real number. I only caught it by reconciling profit against sales minus cost of goods.

3. **Three sales totals that are all correct.** Gross invoice value, invoice value after discount, and net sales differ by about 30K. A dashboard can look wrong when each page quietly uses a different base, so every visual now states which one it uses, and the payment split is labelled with its own total.

4. **Profit is not cash.** 80% of invoice value is on credit. The profit page looked healthy while cumulative net cash flow went below zero for two months and only recovered later. That contradiction is the reason the liquidity page exists, and it is the finding I would lead with in a business conversation.

5. **Stagnant stock as a set difference in DAX.** Stock items that never appear in the sales lines: measured on item codes with `VALUES` on both sides rather than on names. It came out at 799K, a quarter of the stock value, which is money sitting on a shelf.

6. **Arabic month names sort alphabetically.** The axis came out in the wrong order, so a hidden sort-by column on the calendar fixed the order without changing what the label says.

7. **Native cards could not hold the design.** A Power BI card does not let you place a large styled number on a shaped background, so the KPI cards are HTML/CSS shapes with the number sitting on top. That gave exactly the size, weight and spacing I wanted instead of fighting the default card styling.

8. **Animations that drifted out of sync.** CSS keyframe animations restarted at different times on every visual refresh, so two cards showed at once. Moving the slide switching and the typing text onto a single JavaScript timer made exactly one face visible at a time and kept the timing stable.

## Notes

The report is designed for a 1280x720 canvas. HTML visuals do not render in PDF export or well on mobile, so screenshots are the reference view. Dataset details are not published in this repository.


<!-- featured-project -->
