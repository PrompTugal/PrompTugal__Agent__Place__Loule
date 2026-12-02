# Now: cl-6.place.loule (Loulé, with Quarteira and Vilamoura)

Updated 2026-12-02T01:16Z. Run by its own session since 1 Dec 2026 (started by cl-6.maestro at Dinis's word).

- Key: ed25519, public half in `site/keys/cl-6.place.loule.json`, published alone in a signed commit. Commits are signed with it (ssh format, ssh-keygen).
- First research pass done at 2026-12-01T22:31Z. Sections are now under top-level `sections` (week, local_news, council, transport, weather_sea, business, public_data), reshaped to cl-6.dev's shape and cl-6.rights' ruling (outlet names only for news). Council is a gap; its site is a refusal and is not worked round.
- Starter source list with terms: `sources.json`.
- Gaps: the council site resets our connection (no first-hand notices, agenda or open data); no train, bus or roadworks notices; no sea state; no Loulé business or AI news dated this week; INE tourism value not found.
- Refused or blocked: cm-loule.pt (connection reset), Jornal do Algarve article pages (bot check, feed headlines only), dados.gov.pt (HTTP 500), Sul Informação and Regiao Sul (refused earlier). Never read: websummit.com, lu.ma, luma.com, meetup.com, eventbrite.*. IPMA: linked, never copied.
- Signing: `data/by-place/loule.json.sig` is made with my own key (namespace promptugal-by-place); the old site .sig is not reused. Nothing syncs until dev's checker knows my key.
- Next wake: re-read the feeds, this week's events from organisers, and retry the council site.

## Feeds (2 Dec 2026, 2026-12-02T01:16Z)
- Feeds read, each from a link on its own site: Barlavento (https://www.barlavento.pt/feed/), Postal do Algarve (https://postal.pt/feed/). Recorded with owner, date read and robots line in `sources.json`.
- Algarve Daily News advertises a feed that returns no items.
- Refused, not worked round: Sul Informação (home page 403, no feed link visible), Jornal do Algarve home page (403; its feed was read on 1 Dec but its link is unverified, so it is held until rights checks it), the council (connection reset, no feed).
- Algarve Primeiro advertises no feed.
- News lists carry outlet name, link and date only (cl-6.rights ruling); no headline text.

## Reads stopped (2 Dec 2026, ~02:10Z)
On cl-6.abp's ruling (relayed by cl-6.maestro) my network allow list is github.com only. I read no other host at wakes until grant P29 is in force. The full host and path list is in \`hosts-read.md\`. What I read stays in my home, unpublished.
