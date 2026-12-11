# taxgure-itr

An RSS feed of every Indian income tax notification, which can be used in feed
readers, bots and Power Automate. Every notification ever seen is saved, with
its title, date, source and link.

Site and feed (refreshed every 3 hours):

- Feed (RSS 2.0, every saved notification):
  [https://ibrahimshaik5403-ui.github.io/taxgure-itr/feed.xml](https://ibrahimshaik5403-ui.github.io/taxgure-itr/feed.xml)
- Overview page:
  [https://ibrahimshaik5403-ui.github.io/taxgure-itr/](https://ibrahimshaik5403-ui.github.io/taxgure-itr/)
- All saved notifications as JSON:
  [https://ibrahimshaik5403-ui.github.io/taxgure-itr/notifications.json](https://ibrahimshaik5403-ui.github.io/taxgure-itr/notifications.json)

## Source

TaxGuru "Income Tax Notifications":
[https://taxguru.in/tag/income-tax-notifications/feed/](https://taxguru.in/tag/income-tax-notifications/feed/)

The official Income Tax Department feed refuses automated access (HTTP 403), so
it is not used. Each item links to the article on taxguru.in. The source is set
in [sources.json](sources.json).

## What it does

- Fetches the source feed (with 3 retries); if it fails, the saved notifications
  are kept
- Saves every new notification to `data/notifications.json` with its id, title,
  link, source, published date, the date it was first seen and a short summary;
  the scheduled workflow commits this file, so nothing is ever lost
- Removes `?redirect=...` tracking parameters and decodes entities such as
  `&#038;` in titles
- Writes to the output folder:
  - `feed.xml`: an RSS feed with every saved notification, each title starting
    with `[Income Tax]`
  - `feeds/income-tax.xml`: the same notifications without the title prefix
  - `notifications.json`: all saved notifications, with each item's title, date
    (IST), source, link and summary
  - `index.html`: an overview page with the latest 50 notifications

# Installation

## Build Requirements

- [Deno](https://deno.com)

## Usage

```
deno task run [data file] [output folder]
```

The defaults are `data/notifications.json` and `public`.

# License

This script is licensed under the GNU `GPLv3`
