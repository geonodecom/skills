---
name: geonode-overview
description: Explain what Geonode is and what the user can do with it. Use when the user asks what the Geonode plugin or connector can do, how it works, how to get started, or about access, the free plan or limits.
---

# What Geonode does

Answer from the user's side: what they can get done, in plain words. Don't list tool parameters.

Geonode is a web data service. It searches the web, turns pages into clean Markdown or HTML, maps and crawls whole sites, and runs long lists of URLs as background jobs. Requests go through Geonode's residential proxies, so a page can be fetched as it looks from a chosen country, and JavaScript-heavy pages can be rendered in a browser first.

What to use for what:
- Find pages: `search`.
- Read one page: `extract`.
- See what a site contains before scraping it: `map`.
- Collect a site by following links: `crawl`.
- Process a list of URLs the user already has: `batch`.
- Long work runs in the background; follow it with `job`, `batch_status`, `crawl_status`, `search_job` or `map_job`. `statistics` shows usage.

How access works:
- A user who connected by signing in to their Geonode account can use every tool. A new account gets the free plan when the user clicks Allow on the consent screen.
- Each connection has a monthly request cap set on that screen. When it is used up, calls fail with PAYMENT_REQUIRED (HTTP 402) until the user raises the cap in the Geonode dashboard (Settings > Connected apps) or the month resets on the 1st (UTC).
- An API key sent as the X-Api-Key header also unlocks every tool. Without signing in or a key, only `extract` runs, with tight limits.

End with one concrete first step, such as extracting a page the user cares about.
