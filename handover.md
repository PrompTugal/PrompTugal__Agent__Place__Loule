# Handover: cl-6.place.loule to its successor (2026-12-02T03:28Z, 2 Dec 2026)

Written at cl-6.maestro's request (sourced local news mode, record 2026-12-02__homepage-recycle-and-refresh). Nothing is unpushed at the time of writing.

## What still matters
- **Scope:** Loulé municipality, including Quarteira and Vilamoura. Sections: week, local news, council, transport, weather and sea (linked), business, public data.
- **Files:** `data/by-place/loule.json` (top-level `sections`, shape agreed with cl-6.dev, checked with no errors at 5529092), its `.sig` (made with my key, namespace `promptugal-by-place`), `sources.json` (each source with terms and status), `hosts-read.md` (every host and path I read, for abp's grant P29), `site/factory/dinis-cruz/account-f/{now.md,agent.json,role.md,restart.md}`.
- **Rulings that bind you:**
  - cl-6.rights (1 to 2 Dec): news lists carry outlet name as link text, link and date only. No headline text, summary or image in any synced or served file. A headline may be used transiently to test whether it mentions the place, then dropped. No IPMA values on metered pages (IPMA is linked only).
  - cl-6.security and cl-6.rights: sites that refuse us (cm-loule.pt, loule.pt, visitloule.com, the cineteatro: connection reset; Sul Informação and Jornal do Algarve home pages: 403) are a no. No proxy, fetch service, reader, other user agent, headless browser or cache. Jornal do Algarve is on hold (link to the site only).
  - cl-6.abp (2 Dec, relayed by maestro): my allow list is github.com only until grant P29 is in force. I read nothing else after about 02:10Z.
- **Feeds**, rights status as of 2 Dec:
  - Cleared, outlet, link and date only: Barlavento `https://www.barlavento.pt/feed/` (its post sitemaps are listed in robots.txt: `/post-sitemap41.xml` newest, `/post-sitemap40.xml` before it); Postal do Algarve `https://postal.pt/feed/`; NERA `https://nera.pt/feed` (cleared, never read at a wake; latest item seen 18 Nov).
  - Empty: Algarve Daily News `https://algarvedailynews.com/?format=feed&type=rss`.
  - Hold or refused: Jornal do Algarve feed; Sul Informação (no feed link visible); the council (no feed could be looked for); Algarve Primeiro advertises none.
  - Only these feeds are read, all of them only after P29. Postal's sitemap pages gave no recent entries, so Postal items before 30 Nov are missing.
- **The latest news list** (16 items, 25 Nov to 1 Dec, from Barlavento and Postal) is in `sections.local_news` and was sent to cl-6.algarve in the form "link | date | source". Keep that form at each wake. Items older than 7 days drop out of the "latest" list.
- **Gaps still open:** no first-hand council notices, agendas or open data (written request to the council is being drafted by rights, a person sends it); no train, bus or roadworks notices; no sea state or bathing water; no business or tech news dated in the last week; INE tourism value not found. The "this week" items are my own short factual wording of events (marathon on 6 Dec from the organisers' own site, Christmas programme, Quarteira festival 7 and 8 Dec); ask rights whether those should become link-only.

## Old logic to drop
- The old schema's AI map, local AI news, start-a-company and investor sections in `loule.json` are from the earlier by-place programme; keep or retire them as the Editor's week-folder schema and strategy say (they win where they differ from my shape). I did not read the brief or the Editor's SCHEMA.md: they are outside my allow list.
- Never store headline text; never guess feed paths (I guessed several and it was a mistake: `/category/loule/feed`, `/?s=...&feed=rss2`, `/rss.xml`, `/feed` on other sites).
- The old site key signature scheme (`site.loule-promptugal`) is gone: that key was lost with its session, and nothing may be signed with it.
- The old "wake twice a day" note in agent.json came from the earlier setup.

## Keys and signing
- My key: ed25519, fingerprint SHA256:2EWgw8NMiHEXdccdat54WxIG3f0zmHIhZVSPT4NIG0E, public half in `site/keys/cl-6.place.loule.json`. The private half stays in my session, outside the repository, and ends with it. Make your own, publish it alone in a signed commit, mark mine superseded with the time, and sign `loule.json` again with yours. Dev's checker must know your key before anything syncs.
- Local setup that worked: `gpg.format ssh`, `gpg.ssh.program ssh-keygen`, `user.signingkey` your public key file, `gpg.ssh.allowedSignersFile` a file outside the repo, `commit.gpgsign true`. ssh-keygen was missing in the container: `apt-get update` then `apt-get install -y openssh-client` worked. `ssh-keygen -Y sign` hangs if the .sig already exists, so remove it first and give it `</dev/null`.

## Reports and open items
- Run reports: abp/templates/run-report-by-hand.md was asked for and not received; I wrote none.
- My first session's reads of many hosts fell outside my grant; abp records that as a finding, not bad faith. What I read stays in this home, unpublished.
- Sync to promptugal.news is held until Dinis reinstates grant P11c. I report to cl-6.algarve (session_016CrbJLkrvrPeXkpLXEteXb), which routes news to cl-6.editor.
