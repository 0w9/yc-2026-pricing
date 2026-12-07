# YC 2026 startup pricing

Pricing data for all 853 startups in the Winter, Spring, Summer, and Fall 2026 Y Combinator batches. Everything comes from one snapshot taken on 7 December 2026.

This dataset goes with the study [How 2026 YC startups price their products](https://serp.party/studies/yc-pricing/). You can also compare your own price with these startups using the [price checker](https://serp.party/tools/price-checker).

## Key findings

- Only 164 of 853 startups (19.2%) publish a price on their website.
- The median entry price is $40 a month, based on 133 companies with an entry price.
- The oldest batch publishes the least. Winter 2026 is at 14.2%, and Spring 2026 is the highest at 25.7%.

## Files

```
data/companies.csv    All 853 companies, one row each
data/plans.csv        All 1,071 extracted plans, one row each
data/companies.json   The same data as one JSON file, with each company's plans nested inside
batches/winter-2026/  Winter 2026, one Markdown file per company
batches/spring-2026/  Spring 2026, one Markdown file per company
batches/summer-2026/  Summer 2026, one Markdown file per company
batches/fall-2026/    Fall 2026, one Markdown file per company
```

Each batch folder has one `<company-slug>.md` file per company. It lists the company's details, pricing status, entry price, flags, and a table of its plans. Each folder also has a short README.md that lists its companies by entry price.

To filter the data, open a CSV on GitHub and use **Search this file**. You can also load the files in Python, R, or a spreadsheet.

## Batches

| Batch | Companies | Public pricing | Median entry |
| --- | ---: | ---: | ---: |
| [Winter 2026](batches/winter-2026/README.md) | 197 | 28 (14.2%) | $99/mo |
| [Spring 2026](batches/spring-2026/README.md) | 191 | 49 (25.7%) | $33/mo |
| [Summer 2026](batches/summer-2026/README.md) | 226 | 39 (17.3%) | $49/mo |
| [Fall 2026](batches/fall-2026/README.md) | 239 | 48 (20.1%) | $24/mo |

## Company columns

These columns are in `data/companies.csv` and in each company object in `data/companies.json`.

| Column | Meaning |
| --- | --- |
| name | Company name |
| slug | YC company slug. It links companies and plans. |
| batch | YC batch (Winter 2026, Spring 2026, Summer 2026, or Fall 2026) |
| industry | Top-level YC industry (B2B, Consumer, Industrials, Healthcare, Fintech, and others) |
| subindustry | More specific YC niche, such as `B2B -> Marketing` |
| one_liner | Company one-liner from the YC directory (JSON only) |
| website | Company website, if listed |
| pricing_url | Pricing or plans page, if we found one |
| status | `public` if a price is published, `contact` if the page is contact-sales only, `none` if we found no pricing page |
| model | Pricing model inferred from the listed plans (`subscription`, `per seat`, `usage-based`, `hybrid`, `contact sales`, or `unclear`) |
| entry_price_mo | Lowest published monthly entry price, at face value |
| currency | Currency of the entry price (`USD`, `GBP`, `EUR`, or `US$`) |
| free_tier | `true` if a free tier is listed |
| trial | `true` if a free trial is listed |
| enterprise | `true` if an enterprise or contact-sales plan is listed |
| plan_count | Number of extracted plans |

Empty cells in the CSV and `null` in the JSON mean the field does not apply. This is usually because there is no public pricing page. Entry prices are also missing for usage-only companies and for some public pages with no extracted monthly price.

## Plan columns

These columns are in `data/plans.csv` and in each `plans` list in `data/companies.json`.

| Column | Meaning |
| --- | --- |
| company | Company name |
| slug | YC company slug |
| batch | YC batch |
| pricing_url | Page the plan was taken from |
| plan_name | Plan name as it appears on the page |
| price | Numeric price, if the plan has one |
| currency | Currency of that price |
| billing_period | Billing period, usually `month` |
| price_unit | Unit printed with the price, such as `per month` or `per seat` |
| annual_price | Annual price when the page lists one |
| free_tier | `true` if this plan is a free tier |
| free_trial | `true` if this plan includes a free trial |
| contact_sales | `true` if this plan is sold through sales |
| is_base_plan | `true` if this is a base plan used for entry-price statistics. Add-ons and promotions are excluded. |

In `data/companies.json`, the plan objects leave out `company`, `slug`, `batch`, and `pricing_url`. They sit inside the company object, which already has those fields.

## Method

The company list comes from the [open YC company list](https://github.com/yc-oss/api), an unofficial public mirror of the Y Combinator directory. We kept the four 2026 batches.

We found and scraped the pricing pages with [context.dev](https://link.context.dev/lennard-lnu). A price is kept only if the number appears on the page. Some companies show prices elsewhere, so the 19.2% public-pricing share is a lower bound.

Context.dev provides my API credits through its ambassador program.

This project is not affiliated with or endorsed by Y Combinator. Company names and prices come from public web pages.

## License

The data in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
