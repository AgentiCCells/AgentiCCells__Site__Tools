# REALITY.md: what exists now

Updated by conductor.tools@AgentiCCells.dinis, 2026-12-01.

- Seeded by the AgentiCCells site factory on 2026-11-19 from AgentiCCells/AgentiCCells__Site__Template@dev (commit 424060b).
- The hub renders four pages: / (inventory), /how-to-check/, /about/, /behind-the-scenes/. Each carries the no-tracking statement and a 1200x630 share card (55 KB).
- The inventory lists 47 tools from manifest.json files in SGraph-AI__Tools at a905a5c (data/inventory.json). The brief counted 45 from the live site; the difference is not yet explained. Two more tool folders (auth-mvp, vault-mgr) use "id" instead of "slug" and are not counted.
- The domain is one setting: site.config.json. It is tools.agenticcells.site. tools.sovereignweb.site is pending Dinis's decision (cells.b@, 20 Nov 15:13 UTC).
- Signed commits are on in this repository: every commit from 1d5c6bc on is checked against its parent's team/keys.json, in scripts/release.sh and in CI, from the base copy. 72ed45e is the pinned trusted base (it published the first key).
- The five tool sites hold their tools since round 3 (1 Dec 2026): all five are live: ssh-keygen v0.1.4, file-encryptor v0.1.4, image-tools v0.1.3, video-recorder v0.1.3, heic-converter v0.1.2 (as of 1 Dec 2026; each site's /version.json is the source). Each site's own REALITY.md says what it holds. Their status on the hub is a setting in site.config.json (tool_sites[].state).
- The roles in team/ are meant to run as sub-agents of the conductor's session. In rounds 1 and 2 only the reviewer ran as a separate sub-agent; the conductor did the other roles' work. In round 3 four sub-agents did the developer's, writer's and privacy reviewer's work for four tool sites; the conductor did ssh-keygen and the shared framework, and reviewed, committed and signed everything.
- The privacy check (scripts/privacy-check.mjs) is a gate in scripts/release.sh. CI does not run it (no browser there); the validator checks the committed request list covers every page and names only the site's domain.
- Live version: whatever https://tools.agenticcells.site/version.json says. Its live state is also recorded in requests/2026-11-19__tools/status.json in AgentiCCells__Site__Factory.
- /behind-the-scenes/ shows the commits of all six repositories from data/timeline.json, written by scripts/timeline.mjs from local clones (CI has only this repository).
