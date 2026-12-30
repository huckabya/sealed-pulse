# Sealed Pulse

A dashboard that follows what sealed Pokémon TCG products sell for, day by
day: booster boxes, Elite Trainer Boxes, bundles, tins and collections from
the English sets of the last twelve months.

**Live page:** the link in this repository's About panel. Filter by product
type or set, sort the list, open a product for its price chart, and see how
each set is doing. "How it's built" on the page tells the story below.

The full project is private. This repository only puts the page online.

## How it works

```mermaid
flowchart LR
  feed["Price feed<br>once a day"] --> jobs["Scheduled jobs<br>GitHub Actions"]
  jobs --> store["Encrypted Parquet files<br>Cloudflare R2"]
  store --> analysis["Analysis<br>DuckDB"]
  analysis --> page["Static page<br>GitHub Pages"]
```

There is no server to look after. A final check reads each finished page and
refuses anything that is not on a short list of what may be public. If a check
on the page fails, the last good page stays online.

## Working with AI

The project is planned, written and reviewed with Claude, in a fixed way:

- **A plan and a decisions log.** Larger work starts as a written plan.
  Decisions are logged with the reason and who made them.
- **Separate sessions.** One AI session builds. Larger work is reviewed by
  another, which did not write the code.
- **Tests that are tested.** Tests are written with the code. Important guards
  are broken on purpose, to check that a test notices.
- **Releases from tags.** Changes arrive as tested pull requests; releases are
  tagged and given notes automatically.
- **A person decides.** A person approves every merge and release, and holds
  the keys. By rule, AI sessions work without them.

## Data and design

- **Data:** a day of sealed prices has to pass the checks before it is saved,
  and a saved day is not rewritten. Price measures use prices up to their
  date, so a past result isn't colored by later prices.
- **Design:** the page is one file with no framework and loads nothing from
  other sites. It works on a phone, in light and dark, and from the keyboard.

## Credits

Prices are TCGplayer market prices, provided by [TCGCSV](https://tcgcsv.com).
This project is not affiliated with TCGplayer, TCGCSV or The Pokémon Company.
Nothing here is financial advice.

All rights reserved; for viewing only.
