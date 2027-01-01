# Public metadata operations

Availability depends on the [live service catalog](https://reachsocial.dev/v1/services) and your key scopes. These 24 actions cover research and readership data. Existing keys keep their permissions. Use one request per operation. For recovery, retain the original request key and input.

Results are under `data.items`. Wikipedia metrics cover English Wikipedia and take a calendar month in UTC. Country counts are ranges. No article, comment or post bodies are included. Display data.attribution next to results when present. For Wikipedia and Wikidata, identify the Wikimedia Foundation as the service provider.

| Operation | Inputs | Example |
| --- | --- | --- |
| `crossref.affiliation_works` | Search text | `{"query": "robotics"}` |
| `crossref.author_works` | Search text | `{"query": "Darwin"}` |
| `crossref.books` | Search text | `{"query": "robotics"}` |
| `crossref.conference_papers` | Search text | `{"query": "robotics"}` |
| `crossref.datasets` | Search text | `{"query": "robotics"}` |
| `crossref.journal_articles` | Search text | `{"query": "robotics"}` |
| `crossref.journal_works` | Journal ISSN | `{"issn": "0028-0836"}` |
| `crossref.journals` | Search text | `{"query": "robotics"}` |
| `crossref.publishers` | Search text | `{"query": "robotics"}` |
| `crossref.search` | Search text | `{"query": "robotics"}` |
| `openalex.funders` | Search text | `{"query": "open"}` |
| `openalex.institutions` | Search text | `{"query": "open"}` |
| `openalex.publication_trend` | Search text | `{"query": "open"}` |
| `openalex.publishers` | Search text | `{"query": "open"}` |
| `openalex.sources` | Search text | `{"query": "open"}` |
| `openalex.topics` | Search text | `{"query": "open"}` |
| `openalex.works` | Search text | `{"query": "open"}` |
| `wikidata.search` | Search text | `{"query": "robotics"}` |
| `wikidata.social_ids` | Wikidata item ID | `{"entity": "Q23548"}` |
| `wikipedia.article_views` | English Wikipedia page title, UTC month (YYYYMM) | `{"article": "Robotics", "month": "202611"}` |
| `wikipedia.countries` | UTC month (YYYYMM) | `{"month": "202611"}` |
| `wikipedia.devices` | UTC month (YYYYMM) | `{"month": "202611"}` |
| `wikipedia.top` | UTC month (YYYYMM) | `{"month": "202611"}` |
| `wikipedia.views` | UTC month (YYYYMM) | `{"month": "202611"}` |
