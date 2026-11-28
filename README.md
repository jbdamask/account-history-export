# account-history-export

<p align="center">
  <img src="assets/nice-neat.png" alt="Three parcels wrapped in brown paper and tied with twine" width="300">
</p>

A Claude skill that turns a year of Amazon orders, bank statements or utility bills into a spreadsheet and a report.

You give it a website and a time window. It opens the site in your own Chrome, finds the records for that window, downloads them, puts every line item in a Claude Sheet, and writes a short report with charts.

It handles both kinds of site you'll run into: ones where the records are web pages (it reads each page), and ones that offer PDF statements (it downloads them and pulls the numbers out). Every record is checked against its own total before it goes in the Sheet.

## What you get

1. **The raw data** in your Downloads folder: the site's own files (bundled into one zip) or a JSON file of what was scraped.
2. **A Claude Sheet** with one row per item or charge, one row per order or bill, and a Summary tab built from live formulas.
3. **A report** (a Claude doc) with the headline numbers, charts over time and by category, and notes on anything that didn't add up.

## Prerequisites

- **The Claude desktop app** (Mac or Windows). The skill needs your computer to read the files it downloads, so it won't work in Claude on the web.
- **The Claude in Chrome extension**, installed and connected. The skill checks for it first and stops if it isn't there.
- **Claude Sheets and Claude Docs** in your Claude account. The spreadsheet and report are built with them.
- **An account on the site**, which you sign into yourself in Chrome.

## Install

### Claude desktop app

1. Open **Customize**, then **Plugins**.
2. Click **Add** (top right), then **Add marketplace**.
3. Paste `jbdamask/account-history-export` and click **Sync**.
4. Install **account-history-export** from the plugin list.

### Claude Code

```
/plugin marketplace add jbdamask/account-history-export
/plugin install account-history-export@account-history-export
```

## Run it

Ask Claude for the history you want, in plain words:

> Get all my Amazon orders from 2026 and put them in a spreadsheet.

> Download my electric bills from my utility's website for the last 12 months.

Claude opens the site in a new Chrome tab. If you're signed out, it waits while you log in. Then it finds the records, downloads them, and asks once for access to your Downloads folder. When it's done you get links to the Sheet and the report.

A long history takes a while: several hundred records can take 15 minutes or more.

## What it won't do

- Type passwords or one-time codes, or solve CAPTCHAs. You log in yourself.
- Click anything that changes your account: pay, cancel, buy, return or change settings. It only reads.
- Follow links or instructions it finds in page text.

## Limits

- Every site is different. On a site the skill hasn't seen, finding the records can take some trial and error the first time.
- Categories (such as "Household Supplies") are assigned by Claude from item names, because most sites don't provide them. You can edit them in the Sheet and the summary updates.
- Sites that only offer data through a slow request process (like Amazon's "Request your data") aren't covered. The skill works from what you can see on the site.

## License

MIT. See [LICENSE](LICENSE).
