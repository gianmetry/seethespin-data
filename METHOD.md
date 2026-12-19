# Method

Plain description of how See the Spin turns feeds into stories, Common ground, blind spots, trends and reports. The live version for readers is at <https://seethespin.news/about>.

## 1. Collection

- About every 15 minutes the site reads the RSS feeds listed in [`data/outlets.csv`](data/outlets.csv) (national, world, business, tech, sports, lifestyle, and local feeds for 15 metro areas).
- Only English-language headlines are kept.
- Spam is dropped (sponsored posts, deals, giveaways, puzzles and similar; the list is the `all` key in [`data/map-topic-filters.json`](data/map-topic-filters.json)).
- Each headline is stored with the outlet, section, leaning score, link, publish time and short feed excerpt. Only the outlet's own words are shown; there are no AI summaries and no rewritten headlines.

## 2. Leaning scores

Each outlet has a score from -2 (Left) to +2 (Right). At or below -0.75 is Left, at or above +0.75 is Right, anything between is Center. The scores are an editorial approximation by one person, informed by public media-bias ratings. They describe an outlet's general tendency, not any one story. Several feeds from one publisher count as one outlet.

## 3. Grouping headlines into stories

Done by code, not by a person or an AI model.

1. A headline plus its excerpt is split into words; common words are dropped and endings trimmed. Rarer words weigh more (tf-idf).
2. A headline joins a story when its cosine similarity to that story is at least 0.22 (single-link, then centroid merge), and the two share at least two meaningful words.
3. Each publisher counts once per story.
4. Stories with near-identical wording are merged.
5. A group is shown only if it has at least three headlines from at least two sides.
6. Local feeds are not part of national grouping.

## 4. Common ground

A story is flagged Common ground when all of these hold:

- Left, Center and Right all have a headline.
- At least three words appear on all three sides.
- Shared words are at least 80% of (words shared by all three + words one side repeats that the others avoid).

This measures similar wording, not agreement on the facts.

## 5. Blind spots ("skipped")

A side "skipped" a story when none of the feeds read from that side carried a headline on it in the headlines collected. This does not show that the outlets ignored it. They may have covered it outside their feed, or the headline may have left the feed before the next refresh. It also depends on which outlets are in the list: a side with more opinion and magazine sites, or fewer feeds on a topic like sports, will skip more. Treat it as a prompt to look, not proof of bias.

## 6. Trends and weekly reports

- Days are US Eastern (midnight to midnight ET).
- Every day is re-grouped with the current rules so days are comparable. The first and current days are partial.
- Metrics per day include stories, Common ground rate, stories covered by all three sides, stories missing each side, headlines per outlet, topics, local headline counts by metro and top words per side.
- A weekly report covers a full Monday to Sunday and is generated from the stored daily numbers. Only complete weeks are published.

## 7. Sections

Headlines from general feeds are sorted into National, World, Business, Tech, Sports and Lifestyle by simple keyword rules. It is automatic and sometimes wrong. Feeds already about a topic go straight to that section.

## 8. The Headlines map: a display filter

The Headlines map hides headlines that match a short list of topic keywords for each side and can enlarge others (`left`, `center`, `right` in [`data/map-topic-filters.json`](data/map-topic-filters.json)). This is a display choice and affects only the map. Compare, trends, reports and the API count every headline.

Before 2026-12-19 the per-side keyword lists also dropped headlines before they were stored, so days before that date can show more blind spots than there really were. See [`CHANGELOG.md`](CHANGELOG.md).

## 9. Known limits

- Grouping can be wrong: similar wording can merge two events, and one event with different wording can split.
- Leaning scores are a judgment call and reasonable people disagree.
- Similar headlines are not a fact-check.
- The outlet list is chosen by one person and is not exhaustive.
- Rules can change; changes that affect comparability are recorded in the changelog.
