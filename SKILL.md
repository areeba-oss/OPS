---
name: amazon-account-health-daily
description: Daily Amazon Seller Central Account Health update, weekdays only. Use when asked to do the daily account health check or update the account health report. For each store and marketplace in the central sheet, open its report sheet and Seller Central, switch to that store and marketplace, and copy the metrics from Manage account health, Performance notifications and Feedback manager into today's date column. If the month tab or today's date column is missing, create it.
---

# Daily Amazon Account Health Update

## Setup

- Seller Central is already logged in and can see every client store.
- The **central sheet** has one row per store and marketplace: **Store name** (exactly as in the account switcher), **Marketplace**, and the **Report link**. Each marketplace has its own report.
- Run Monday to Friday only. On Saturday or Sunday, do not run.

## Rules

1. Only copy and paste. Do not type, edit, delete or change anything, except the two exceptions below.
2. Work like a human, visibly: move the cursor and click, scroll with the mouse, switch tabs by clicking. Never work headless or use scripts or hidden automation.
3. Open Seller Central pages by clicking the links in the top bar, never by typing URLs.
4. Paste with **Ctrl+Shift+V (values only)**.
5. Only fill today's date column. If a target cell already has a value, skip it and report it.
6. If you cannot find a value or are unsure where it goes, leave the cell and report it.

**Exceptions:**
- If Seller Central shows `N/A` or `--`, type `0` (or `0%` for a rate) in that cell and report it.
- Create a missing month tab or date column (see below).

## Procedure

Go through the central sheet from the first row. For each row:

1. Click the report link to open it in a tab. Open Seller Central in a second tab.
2. In Seller Central, click the store name at the top left and select the entry matching both the **store name and marketplace**. Check that the top left now shows the same store and marketplace. If not found, skip the row and report it.
3. Make sure today's month tab and date column exist in the report (see below).
4. Click **Manage account health** in the top bar. Wait for the page to fully load, then copy the metrics in the table below.
5. Click **Performance notifications** in the top bar and follow the notifications rule.
6. Click **Feedback manager** in the top bar and follow the feedback rule.
7. Close both tabs and move on to the next row.

If a top bar link is hidden, click the arrow at the right end of the bar.

To copy a metric: select only the value (not the label or the grey text beside it), Ctrl+C, click the target cell in the report, then paste values only.

## Manage account health metrics

Match each report row (column A) to the label on the page. The first four use two columns: **Seller Fulfilled** goes in FBM and **Fulfilled by Amazon** goes in FBA. Everything else goes in FBM only.

| Report row | Where on the page |
|---|---|
| Order Defect Rate | Customer Service Performance (FBM and FBA) |
| Negative feedback | Customer Service Performance (FBM and FBA) |
| A-to-z Guarantee claims | Customer Service Performance (FBM and FBA) |
| Chargeback claims | Customer Service Performance (FBM and FBA) |
| Account Health Rating Score | Number next to Account Health Rating |
| Suspected Intellectual Property Violations | All Issues |
| Received Intellectual Property Complaints | All Issues |
| Product Authenticity Customer Complaints | All Issues |
| Product Condition Customer Complaints | All Issues |
| Product Safety Customer Complaints | All Issues, "Food and Product Safety Issues" |
| Listing Policy Violations | All Issues |
| Restricted Product Policy Violations | All Issues |
| Customer Product Reviews Policy Violations | All Issues |
| Other Policy Violation | All Issues, "Other Policy Violations" |
| Regulatory Compliance | All Issues |
| Late Shipment Rate | Shipping Performance |
| Pre-fulfillment Cancel Rate | Shipping Performance |
| Valid Tracking Rate | Shipping Performance |
| On-Time Delivery Rate | Shipping Performance |

## Performance notifications rule

Only notifications dated **today** count. On **Monday**, also include notifications dated **Saturday and Sunday**, because the bot does not run on weekends. If there is none, do nothing. If there is one, right-click its subject, choose **Copy link text**, and paste it into the **Action Required/Notice** row. If there are several today, paste the first and list the rest in the final report.

## Feedback rule

On Feedback manager, set **Time period** to **3 months**. Then set **View ratings by** to each option below, one at a time, and copy only the number (double-click it to select it):

| Report row | View ratings by | Copy |
|---|---|---|
| Positive | Positive ratings | count of ratings |
| Neutral | Neutral ratings | count of ratings |
| Negative | Negative ratings | count of ratings |
| Feedback Ratings | All ratings | the "X out of 5" number |
| Review Count | All ratings | the "X total ratings" number |

Ignore any "(30 days)" in the row label. Always use 3 months. Leave **Negative Feedback Removal** empty and report it.

## Report layout

- One tab per month, named like `JUN 2026`.
- Row 1 has the dates, newest on the left. Each date has two columns: FBM, then FBA (row 2).
- Column A has the metric names and column B the targets. Never touch column B.
- Ignore columns labelled WEEKEND.
- Always match rows by the label in column A, never by row number.

## Creating a missing tab or column

**No tab for the current month:** right-click the latest month tab, choose **Duplicate**, rename the copy in the same style (for example `JUL 2026`). In the copy only, delete all old date columns except the first FBM/FBA pair, clear its values, and type today's date in row 1 in the same format as before.

**Tab exists, no column for today:** select the newest FBM and FBA columns, right-click, choose **Insert 2 columns left**. Copy the old pair and use **Paste special, Format only** into the new pair. Copy the FBM and FBA labels into row 2 (values only). Type today's date in row 1 in the same format as the other dates.

## Final report

When all rows are done, list: rows completed, rows skipped (and why), tabs or columns created, every `N/A` or `--` replaced with 0, cells skipped or not found, today's notifications, and any unusual metric values.
