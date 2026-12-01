# Too Many Bones Solo Academy

A research-led, multi-page solo and multi-handed learning guide for **Too Many Bones**. This is an independent fan-made learning resource and is not affiliated with Chip Theory Games.

## Website

Expected GitHub Pages URL (deployment must be verified before treating it as live):

https://jamspot.github.io/too-many-bones-solo-academy/

## Structure

- `index.html` — homepage and navigation
- `getting-started.html` — first solo session learning path and setup safeguards
- `rules.html` — verified official battle FAQ rulings
- `gearlocs.html` — character dossier framework and provisional Picket/Patches learning pair
- `tyrants.html` — Tyrant and Baddie research framework
- `expansions.html` — collection register
- `solo-strategy.html` — solo strategy and experiment plan
- `research.html` — official-source register, verified rulings and progress
- `battle-drills.html` — fifteen practical exercises based on official CTG FAQ clarifications
- `assets/style.css` — responsive light theme
- `assets/site.js` — accessible mobile navigation
- `scripts/validate_site.py` — dependency-free local-link, navigation and required-asset checks

## Rules and research standards

1. Use ONLY Chip Theory Games rulebooks, reference sheets, FAQs, errata and official clarifications as rules authority.
2. Use official product pages only to verify product scope and contents, not to override rules.
3. Separate confirmed rules from strategic recommendations, table-tested findings and untested hypotheses.
4. Record game/expansion scope, party size, Gearlocs, Tyrant, source and page/section for rules questions.
5. Do not publish exact setup counts or numbered card sequences until every step is verified against the applicable official rulebook and Tyrant instructions.
6. Do not reproduce complete rulebooks or card text; summarise and cite official sources.
7. Do not use fan guides, forums, videos or third-party summaries as rules authority.

## GitHub Pages

The site uses plain HTML, CSS and JavaScript and does not require a build framework. The repository includes `.github/workflows/pages.yml`, which runs `scripts/validate_site.py` before uploading and deploying the site with GitHub Actions.

**One-time repository setup:** open [Settings → Pages](https://github.com/JamSpot/too-many-bones-solo-academy/settings/pages) and set **Build and deployment → Source** to **GitHub Actions** if this has not already been done. Then check the [Actions runs](https://github.com/JamSpot/too-many-bones-solo-academy/actions) and confirm the build and deploy jobs both pass before treating the website as live.

## Current status — 1 December 2026

- The nine-page site has a responsive light theme and shared navigation; the validator checks that every page links to all nine pages.
- The First Game page now includes the current CTG base-game whole-box component totals, with explicit safeguards that box totals are not per-adventure setup quantities and do not establish Encounter or Trove Loot deck counts.
- The Rules reference now includes five additional General Questions clarifications checked on 29 November 2026: interleaved Resolve the Roll options, the six-Bone Innate +1, out-of-turn Bones, Buff HP cleanup and Revive targeting.
- Both official special-Encounter walkthroughs are documented. Battle Drills now contains fifteen practical exercises; Drills 12–13 cover interleaved roll resolution and the six-Bone Innate +1, Drill 14 covers Ghillie pet activation and upkeep timing, and Drill 15 covers Tink's Bot deployment, single-Bot limit and KO state.
- The Tyrants page records the six rulings currently listed in CTG's official Tyrants FAQ category, including Rol's movement clarification.
- The Research register records the current official FAQ index recheck on 1 December 2026 and links every new clarification directly to CTG.
- Added four official Gearloc FAQ clarifications: Tink can have only one Bot on the Mat; a Bot can Auto-Attack on its deployment turn if its target was declared with Tink's; a deployed Bot remains when Tink is KO'd but cannot be operated by another Gearloc; and Patches cannot heal Bots or other Allies.
- Added CTG’s Ghillie pet timing clarification: pets take their turns before Ghillie’s; upkeep Dex is spent at the start of Ghillie’s turn, and a pet still gets its turn before removal if upkeep is not paid.
- Party-size, Buff HP, Baddie skills, battle timing and special-Encounter notes remain linked to the publisher's own FAQ articles.
- The First Game page explicitly withdraws the earlier unverified Drellen deck recipe. Do not use the old 8-General-card / numbered-Special-Encounter sequence.
- The exact official Drellen setup and numbered Encounter-card sequence remain unresolved. They will not be published until checked against the current official base-game rulebook and Tyrant instructions.
- The validator checks all nine HTML pages, required assets, every page's complete navigation, local links and in-page anchors. Run `python3 scripts/validate_site.py` before publishing.
- GitHub Pages deployment must be checked in Actions after each repository update; do not treat a successful file write or local validation as proof of deployment.
