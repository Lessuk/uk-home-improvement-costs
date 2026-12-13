# UK home improvement price data from Less.co.uk

Price surveys and a regional cost index for common UK home improvement jobs, published by [Less.co.uk](https://less.co.uk). Each CSV here is the same file you can download from its page on less.co.uk, and this repository is updated whenever those files change.

## The datasets

| File | What it covers | Collected | Rows |
|---|---|---|---|
| [less-cost-index-2026-q4.csv](data/less-cost-index-2026-q4.csv) | Home Improvement Cost Index, Q4 2026: six jobs priced in ten regions of Great Britain | Published 26 October 2026 | 60 |
| [less-boiler-service-prices-2026.csv](data/less-boiler-service-prices-2026.csv) | Standard gas boiler service, by region, with the price trend at the same firms since 2019 | 27 to 28 October 2026 | 30 |
| [less-eicr-prices-2026.csv](data/less-eicr-prices-2026.csv) | Electrical installation condition report (EICR) for a three-bedroom house, from electricians and from landlord-certificate companies | 28 to 29 October 2026 | 25 |
| [less-skip-hire-prices-2026.csv](data/less-skip-hire-prices-2026.csv) | 8-yard skip for mixed waste on a private drive, by region | 29 October 2026 | 22 |
| [less-scaffold-tower-hire-prices-2026.csv](data/less-scaffold-tower-hire-prices-2026.csv) | Double-width scaffold tower with a 4.2 m platform, hired for a week, by region | 30 October 2026 | 24 |
| [less-gutter-cleaning-prices-2026.csv](data/less-gutter-cleaning-prices-2026.csv) | Gutter cleaning for a whole house, by house type and region | 1 November 2026 | 24 |
| [less-chimney-sweep-prices-2026.csv](data/less-chimney-sweep-prices-2026.csv) | Sweeping one chimney flue for a stove or open fire, by region | 1 November 2026 | 16 |
| [less-skip-permit-fees-2026.csv](data/less-skip-permit-fees-2026.csv) | Skip permit fees for all 206 highway authorities in Great Britain, each with a link to the council's own fee | Checked 1 November 2026 | 206 |

The full write-up for each one, with charts and caveats, is on less.co.uk:

- Cost index: https://less.co.uk/about/our-data
- Boiler servicing: https://less.co.uk/blog/research/boiler-service-prices-2026
- EICRs: https://less.co.uk/blog/research/eicr-prices-2026
- Skip hire: https://less.co.uk/blog/research/skip-hire-prices-2026
- Scaffold tower hire: https://less.co.uk/blog/research/scaffold-tower-hire-prices-2026
- Gutter cleaning: https://less.co.uk/blog/research/gutter-cleaning-prices-2026
- Chimney sweeping: https://less.co.uk/blog/research/chimney-sweep-prices-2026
- Skip permits: https://less.co.uk/home-improvements/skip-hire/permits

## How the price surveys work

Each survey takes one price per firm for a clearly defined job, as the firm publishes it, in pounds including VAT. For every group (the whole UK, a region or a type of firm) the file gives the number of firms, the median price, and the 25th and 75th percentiles, so half of all prices fall between `p25` and `p75`. The `note` column says when a group has fewer than 30 firms, which prices were included, and where there were too few local firms to give a figure at all.

| Column | Meaning |
|---|---|
| `survey` | Survey name |
| `collected` | When the prices were collected (first and last day) |
| `measure` | The job being priced |
| `group` | Who is included: the UK, a region, a type of firm, or a year for the boiler trend rows |
| `unit` | Always GBP including VAT |
| `firms` | Number of firms in the group |
| `median` | The middle price |
| `p25`, `p75` | The 25th and 75th percentiles |
| `note` | Caveats for that row |

## How the cost index works

The index isn't a survey. For each job it takes the national typical price range from the Less.co.uk quote checker and multiplies it by an official regional building cost factor, so the index is that factor times 100 (UK typical price = 100). England uses the BCIS location factors (December 2025) published by the Department for Education, and Wales uses the Valuation Office Agency's Rating Cost Guide 2026. Scotland has no current official figure, so it's shown at the UK price and left out of the ranking. Each quarterly edition is a fixed snapshot.

Columns: `edition`, `published`, `rank`, `region`, `index_uk_typical_100`, `regional_factor`, `job`, `uk_typical_low_gbp`, `uk_typical_high_gbp`, `regional_low_gbp`, `regional_high_gbp`, `regional_midpoint_gbp` and `cost_guide_url`.

## Skip permit fees

One row for each of the 206 highway authorities in Great Britain: county and unitary councils in England, the London boroughs and the City of London, and every Welsh and Scottish council. Every fee was checked twice, separately, and a third time where the two readings differed. `status` is `fee` (a fee is published), `free`, `none` (no fee published) or `unknown` (we couldn't confirm the fee twice; follow `source_url` to the council's own page). Where a council charges registered skip firms less, `fee_gbp` is the standard fee and the lower one is in `note`. Most councils say nothing about VAT. `fee_year` is the year the fee applies to, and six councils still publish a fee from an earlier year. A permit is only needed when the skip goes on the road.

## Using the data

The data is licensed under [CC BY 4.0](LICENSE): you can share and adapt it for any purpose, including commercial use, as long as you credit Less.co.uk.

Please credit Less.co.uk and link to the page for the dataset you use, for example: "According to Less.co.uk (https://less.co.uk/blog/research/skip-hire-prices-2026)".

Journalists can ask for regional breakdowns or a comment at chris@less.co.uk. If you spot a mistake, open an issue.

## Changes

- 13 December 2026: replaced the June 2026 list of headline price ranges (`uk-home-improvement-costs.csv`) with the eight datasets above. The old file is still in this repository's history.
