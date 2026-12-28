# Sales and operations dashboards for last-mile delivery (demo)

Two interactive dashboards from a last-mile delivery business, rebuilt with generated data so they can be shared in public.

- Overview: https://YOUR-USERNAME.github.io/last-mile-dashboards/
- Sales dashboard: https://YOUR-USERNAME.github.io/last-mile-dashboards/sales/
- Operations dashboard: https://YOUR-USERNAME.github.io/last-mile-dashboards/ops/

> Every merchant, account manager, hub, rider and number in this repository is generated in the browser by a seeded random generator. There is no company data here.

![Overview](screenshots/overview.png)

## Sales dashboard

For account managers and team leads. Last night's orders become this morning's contact list.

![Sales dashboard](screenshots/sales.png)

- Progress to three targets (new sales, same-store growth, retention), set for everyone, a team or one person
- A contact list built by three rules: an order drop, 2 days with no orders (call), or 3 to 30 days with no orders (visit)
- One-click call and visit logging, so a lead can see which flags were worked
- A scorecard per account manager and the merchants growing or slowing most

![Contact list](screenshots/sales-contact-list.png)

## Operations dashboard

For hub leads and regional managers. Every hub's day on one screen, refreshed three times a day in the real tool.

![Operations dashboard](screenshots/ops.png)

- Processed, delivered, returned, in process, delivered within 24 hours and first attempt within 24 hours, each compared with the period before at the same point in time
- Act Now: open parcels past their time limit, by hub and by where they are stuck
- Hub scorecard, pickup funnel, rider productivity and wrong-zone transfers by cause

![Act Now](screenshots/ops-act-now.png)

## How the real dashboards work

1. Python and SQL jobs read replicas of the operational databases on a schedule: nightly for sales, three times a day for operations.
2. Business rules (delivered, backlog, aging, new or inactive merchant) are defined once in code and used on every page.
3. Results are written to a cloud Postgres database with row-level security, so each login reads only its own merchants or hubs.
4. Static web pages show each role its numbers and the next action: a contact list for sales, a late-parcel list for operations.

## This demo

- One HTML file per dashboard: plain JavaScript, hand-drawn SVG charts, no libraries, no tracking, no backend
- Light and dark mode, keyboard support, and a "Show the numbers" table under each chart
- Works on GitHub Pages or opened straight from disk

```
index.html          overview page
sales/index.html    sales dashboard
ops/index.html      operations dashboard
screenshots/        images used in this README
```

To change the before and after examples, open `sales/index.html` or `ops/index.html`, search for `const IMPACT` and edit that list. Those figures are illustrative.
