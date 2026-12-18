# Hosting price history

Dated intro and renewal prices for web hosting plans (shared, WordPress, VPS, cloud and more), checked by hand on each provider's official pricing page.

Maintained by [Hostloupe](https://hostloupe.com/), a hosting & domain price tracker. Every row is one dated check, so you can see how prices move over time, not just today's price.

- **Files:** [`data/prices.csv`](data/prices.csv) and [`data/prices.json`](data/prices.json) (same rows), plus [`data/summary.json`](data/summary.json).
- **Updated:** monthly. The date of the last export is in [`data/LAST_UPDATED`](data/LAST_UPDATED).
- **Licence:** [CC BY 4.0](LICENSE). Free to use, including commercially, as long as you credit Hostloupe (see below).

## Columns

| Column | Meaning |
|---|---|
| `date` | Day the price was checked (YYYY-MM-DD) |
| `provider` | Provider id (slug) |
| `provider_name` | Provider name |
| `type` | Product type id, e.g. `shared`, `vps`, `wordpress` |
| `type_name` | Product type name |
| `plan` | Plan name as the provider shows it |
| `intro_usd_month` | Intro (first-term) price, US$ per month |
| `renewal_usd_month` | Renewal price, US$ per month |
| `intro_term_months` | Months the intro price is billed for (empty if unknown) |
| `note` | Short public note, e.g. "Black Friday" |
| `history_url` | Page on hostloupe.com with the full history and calendar |

## How the prices are collected

- Prices are read from the provider's **official pricing page** and entered by hand, then dated. Nothing is scraped from third-party sites.
- All prices are in **US dollars**, before tax, for the default term the provider shows. Hosting prices are per month.
- A row is added each time a price is checked, even when it has not changed, so a gap in dates means the price was not checked in that period.
- Prices can differ by country, currency, coupon or checkout options. Always confirm on the provider's site before buying.
- This dataset contains **prices only**. It makes no claims about speed, uptime or quality.

## Questions you can answer with it

- **How much does a Hostinger plan renew at?** Filter `provider`, then compare `intro_usd_month` with `renewal_usd_month`.
- **What did a plan cost at this time last year?** Filter `plan` and pick the row with the closest `date`.
- **Which plans raised prices this month?** Group by provider + type + plan and compare the last two dates.

## Use it

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/hostloupe/hosting-price-history/main/data/prices.csv")
```

```js
const rows = (await (await fetch("https://cdn.jsdelivr.net/gh/hostloupe/hosting-price-history@main/data/prices.json")).json()).rows;
```

## Credit

Please credit like this, with a link:

> Source: [Hostloupe hosting price history](https://hostloupe.com/) (CC BY 4.0)

See [`CITATION.cff`](CITATION.cff) for academic citation.

## Found a wrong price?

[Open an issue](../../issues/new?template=wrong-price.md) with the provider, the plan, the price you see and a link to the official page. We re-check and correct it in the next export.
