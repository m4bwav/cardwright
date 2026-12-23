# Research

Related: [CHANGELOG.md](CHANGELOG.md), [LEARNINGS.md](LEARNINGS.md), [TESTS.md](TESTS.md).

## Search plan

Four tracks; every refresh runs at least one query on each, limited to the time since the last check (`<year>` is the current one).

Subject (balance, rarity, print):

- arXiv, newest first: `http://export.arxiv.org/api/query?search_query=abs:%22card+game%22&sortBy=submittedDate&sortOrder=descending&max_results=25`
- `deckbuilder card cost curve balance <year>`; `card game rarity odds pity counter <year>`
- Print: the current template sizes, bleed and sheet rules of The Game Crafter and MakePlayingCards, against the defaults of `cw.py sheet`

Tooling (what already does this job):

- GitHub releases of `andymeneely/squib`; the change log at `https://www.nandeck.com/`
- `path:SKILL.md "card game"` and `path:SKILL.md deckbuilder` on GitHub code search; `https://registry.modelcontextprotocol.io/v0/servers?search=card`

Practice (people who make card games):

- `https://hn.algolia.com/api/v1/search_by_date?query=deckbuilder&tags=story`
- `deckbuilder postmortem card balance <year>`

Testing (is a finding right):

- `automated playtesting card game agents <year>`
- A set with a known answer first: the made-up cards in `tests/`, then the case `action-balance`

## 2026-11-25: first pass
- Prior art: Squib (MIT, Ruby DSL, CSV to PNG and PDF sheets), nanDECK (free, Windows, script-driven), Component.Studio (paid web tool), small Python CSV-to-card scripts. None checks balance or art consistency.
- MCP servers found are TCG lookups (Pokemon, Lorcana, tcgapi); none for design or balance.
- Print: poker 63x88 mm, 3 mm bleed, 3x3 per Letter or A4, 300 DPI.
- Balance: cost-curve buckets (Cubealyzer and mana calculators), the vanilla test, Slay the Spire rarity odds and pity counter.
- Gap filled: set-level, measured art consistency (project art skills rely on human contact-sheet review) and print sheets.
