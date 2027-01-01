# Too Many Bones Solo Academy

A research-led, multi-page solo and multi-handed learning guide for **Too Many Bones**. This is an independent fan-made learning resource and is not affiliated with Chip Theory Games.

## Website

Published GitHub Pages URL (deployment status must be checked against the latest Actions run before claiming new content is live):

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
- `battle-drills.html` — twenty-four practical exercises based on official CTG FAQ clarifications
- `battle-end.html` — official-source battle-results decision procedure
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

## Current status — 1 January 2027

- The ten-page site has a responsive light theme and shared navigation; the validator checks every page, required assets, navigation, local links and anchors. `battle-end.html` is now explicitly included in the required-page list.
- The First Game page now includes the current CTG base-game whole-box component totals, with explicit safeguards that box totals are not per-adventure setup quantities and do not establish Encounter or Trove Loot deck counts.
- The Rules reference now includes five additional General Questions clarifications checked on 29 November 2026: interleaved Resolve the Roll options, the six-Bone Innate +1, out-of-turn Bones, Buff HP cleanup and Revive targeting.
- Both official special-Encounter walkthroughs are documented. Battle Drills now contains twenty-four practical exercises; Drills 12–13 cover interleaved roll resolution and the six-Bone Innate +1, Drill 14 covers Ghillie pet activation and upkeep timing, and Drill 15 covers Tink's Bot deployment, single-Bot limit and KO state; Drill 16 covers Trover's repeatable Active Skills and Heatup destinations; Drill 17 covers official Signal queue-addition timing; Drill 18 teaches the official Gearlocs Need Food Badly critter-stack procedure and alternating multi-Gearloc activations; Drill 19 covers unit movement blockers and occupied spaces.
- The Tyrants page records the six rulings currently listed in CTG's official Tyrants FAQ category, including Rol's movement clarification. On 6 December 2026, the live official FAQ index was re-audited: Battle 7, Baddie Skills and Encounter Terms 13, Tyrants 6, Specific Encounters 2 and General Questions 12; separate Gearloc and expansion categories remain in the index.
- On 28 December 2026, the official CTG FAQ index was rechecked; the live index still lists Battle 7, Baddie Skills and Encounter Terms 13, Tyrants 6, Specific Encounters 2, Loot 3, General Questions 12, and separate expansion and Gearloc groups. The repository's custom workflow run 138 was cancelled before jobs started, but the GitHub Pages build-and-deploy run 116 for the same HEAD commit (010a4c2277596b8f1afe58335ceafbcd79e8060d) completed successfully, including build and deploy. Do not describe the cancellation as a site deployment failure. On 11 December 2026, the official CTG FAQ index was rechecked; it still lists 7 Battle, 13 Baddie Skills and Encounter Terms, 6 Tyrants, 2 Specific Encounters and 12 General Questions articles, with separate Gearloc and expansion categories. On 2 December 2026, the Research register was expanded with a 12-entry cross-reference covering every article currently listed across both pages of CTG's official General Questions category; each entry links to the publisher source and the relevant Academy section.
- Added four official Gearloc FAQ clarifications: Tink can have only one Bot on the Mat; a Bot can Auto-Attack on its deployment turn if its target was declared with Tink's; a deployed Bot remains when Tink is KO'd but cannot be operated by another Gearloc; and Patches cannot heal Bots or other Allies.
- Added CTG’s Ghillie pet timing clarification: pets take their turns before Ghillie’s; upkeep Dex is spent at the start of Ghillie’s turn, and a pet still gets its turn before removal if upkeep is not paid.
- Party-size, Buff HP, Baddie skills, battle timing and special-Encounter notes remain linked to the publisher's own FAQ articles.
- The First Game page explicitly warns against unverified Encounter-card recipes and unsupported campaign-length assumptions; no such recipe is used as setup guidance.
- On 1 January 2027, rechecked CTG's live FAQ index and support hub. Current visible categories: Battle 7, Baddie Skills and Encounter Terms 13, Tyrants 6, Specific Encounters 2, Loot 3, 40 Days in Daelore 1, Age of Tyranny 1, Rage of Tyranny 1, General Questions 12, plus Gearloc-specific categories. The 24-drill count and Signal lesson wording were aligned in this update.
- The earlier label “Drellen” has not been located in the official CTG materials checked so far and is treated as unverified, not as a confirmed Tyrant name. The exact first-adventure setup and numbered Encounter-card sequence remain unpublished until the selected Tyrant, current base-game rulebook and Tyrant instructions can all be checked together.
- The validator checks all ten HTML pages (including `battle-end.html`), required assets, every page's complete navigation, local links and in-page anchors. Run `python3 scripts/validate_site.py` before publishing.
- GitHub Pages deployment must be checked in Actions after each repository update; do not treat a successful file write or local validation as proof of deployment.


## Deployment verification — 10 December 2026

The deployment history must be checked in GitHub Actions after each repository update; older successful runs do not certify later commits. The current official CTG support hub was rechecked on 12 December 2026 and continues to link the base-game rulebook, reference sheets and maintained FAQ index: https://chiptheorygames.com/pages/support/too-many-bones. The linked Dropbox PDF could not be retrieved for direct inspection in this run, so exact first-adventure setup and numbered Encounter sequence remain intentionally unpublished.


## Official-source audit — 27 December 2026

The live CTG support hub and official FAQ index were rechecked on 27 December 2026. The hub currently links the base-game, Undertow, Unbreakable and Splice & Dice rulebooks, the Baddie Skills reference, GARG and Gearloc reference sheets. The FAQ index currently lists Battle (7), Baddie Skills and Encounter Terms (13), Tyrants (6), Specific Encounters (2), Loot (3), 40 Days in Daelore (1), Age of Tyranny (1), Rage of Tyranny (1), General Questions (12), plus Gearloc-specific categories. The FAQ index audit is not a claim that every individual ruling has been re-read. Exact first-adventure setup and numbered Encounter sequence remain withheld until the current base-game rulebook and selected Tyrant instructions are directly inspected together.


## Official-source audit — 29 December 2026

Rechecked the live Chip Theory Games Too Many Bones support hub and FAQ index. The publisher index still lists 13 Baddie Skills and Encounter Terms clarifications, including the Signal 2/3 ruling. Added Battle Drill 23: Signal's numeral is the number of Rounds for which one Baddie is added per Round, not the number added at once. Source: https://support.chiptheorygames.com/support/solutions/articles/33000210165-q-how-many-baddies-do-i-add-to-the-battle-queue-each-round-if-a-baddie-has-signal-2-3-etc-. This is a focused FAQ lesson, not a full base-game setup verification.
