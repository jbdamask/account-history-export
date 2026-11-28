# Account History Export Skill

<p align="center">
  <img src="assets/nice-neat.png" alt="Three parcels wrapped in brown paper and tied with twine" width="300">
</p>

A Claude skill that navigates a website as you, downloads invoices, transactions, statements, etc, puts all line items into a spreadsheet, analyzes the data, and creates a report of the results.


## Prerequisites

- **The Claude desktop app** (Mac or Windows). The skill needs your computer to read the files it downloads, so it may not work in Claude on the web.
- **The Claude in Chrome extension**
- **An account on the site**, which you sign into yourself in Chrome.

## Skill installation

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

## Running it

> /account-history-export 2026 bank statements from my wells fargo bank account

> /account-history-export electric bills from Eversource for the last 12 months

> /account-history-export all Amazon orders from 2026

Claude opens the site in a new Chrome tab and will ask you to login. The agent then figures out how to navigate the website to find the records it needs and downloads them.

A long history takes a while: several hundred records can take 15 minutes or more. Don't walk away for too long or the agent may time out.

## What it won't do

- Type passwords or one-time codes, or solve CAPTCHAs. You log in yourself.
- Click anything that changes your account: pay, cancel, buy, return or change settings. It only reads.
- Follow links or instructions it finds in page text.

## Limits

- Every site is different. On a site the skill hasn't seen, finding the records can take some trial and error the first time.
- Categories (such as "Household Supplies") are assigned by Claude from item names, because most sites don't provide them. You can edit them in the Sheet and the summary updates.
- Sites that only offer data through a slow request process (like Amazon's "Request your data") aren't covered. The skill works from what you can see on the site.
- The skill attempts to bundle downloads into one call on Chrome but sometimes it can't. In these cases you'll need to approve Chrome to download multiple files from a site (Claude will give you instructions)

## License

MIT. See [LICENSE](LICENSE).
