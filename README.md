# See the Spin: open data and methods

[See the Spin](https://seethespin.news) lines up headlines about the same story from Left, Center and Right news outlets, and shows which stories all three sides cover in similar words ("Common ground") and which stories one side skips ("blind spots").

This repository holds the parts that are meant to be checked, reused and corrected:

| File | What it is |
|---|---|
| [`METHOD.md`](METHOD.md) | Exactly how headlines are grouped, how Common ground and blind spots are defined, how trends and weekly reports are computed, and the known limits |
| [`data/outlets.csv`](data/outlets.csv) | Every feed the site reads, with its section, leaning score (-2 Left to +2 Right), side and, for local feeds, metro area |
| [`data/map-topic-filters.json`](data/map-topic-filters.json) | The topic keywords the Headlines map hides or boosts for each side (a display setting, see METHOD.md) |
| [`CHANGELOG.md`](CHANGELOG.md) | Dated changes to the method or data that affect how numbers compare over time |

The code that runs the site is not in this repository.

## Get the live data

Everything below is free, with no key.

- JSON API: <https://seethespin.news/api>
- Daily archive since launch, as JSON or CSV: `/api/v1/history`
- Trends by day: `/api/v1/trends`
- RSS feeds (everything, Common ground only, or one side): <https://seethespin.news/api#feeds>
- Weekly written reports: <https://seethespin.news/reports>

## Use it

Headlines and excerpts belong to their publishers: please link back to the source. The grouping, the leaning scores and the files in this repository can be reused with credit (see [`LICENSE`](LICENSE)).

## Disagree with a score or a rule?

Open an issue, or email help@gianmetry.com. The leaning scores are an editorial approximation by one person, and corrections are welcome.

Built by [Gianmarco Pastore](https://gianmetry.com) in Los Angeles.
