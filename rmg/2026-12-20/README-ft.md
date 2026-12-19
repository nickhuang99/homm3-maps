# Feature Transplant (XL + Impossible) — 2026-12-19

Operator's new method (2026-12-19): **learn from existing maps** — pick maps close to what we
generate, decode their JSON with h3mtxt, find what their authors added (starting heroes, events,
artifacts, monsters, Pandora boxes, signs, timed events …), and transplant those features onto
our own RMG bases.

## 1. Reference survey (118 XL/general maps from the 10,707-map library, seed 7, 25–200 KB)

`scan_features.py` + `sample120.txt` + `sample-features-{A,B}.json` (full per-map counts).
Highlights over 118 decodable maps (2 unreadable skipped):

| feature | how many maps | richest example |
|---|---|---|
| Pandora box (class 6) | 63 | Desafio_Final (66 boxes, all guarded + flavour messages) |
| EVENT object (class 26) | 77 | Desafio_Final (186 objects: gold/resources/skills/spells/creatures) |
| timed_events | 78 | slstuyg (191 events: gold -99999 trick, repeat_after_days) |
| heroes_settings | 20 | 三国志 (155) |
| custom_heroes | 16 | 三国志 (155) |
| rumors | 31 | 天使的荣耀 (15) |
| signs (class 91) | — | slstuyg (19), 三国志 (26) |
| prisons | — | 英雄的心测试版 (52) |

Deep reads: `Desafio_Final` (EVENT template AVZevnt0.def, guardian stacks, msg), `slstuyg`
(timed events: name/message/resources/affected_players/day_of_first_occurence/repeat_after_days),
`三国志` (heroes_settings / custom_heroes / signs), `天使的荣耀` (rumors).

## 2. What was transplanted (4 maps, on the 4 XL-IMM bases of 2026-12-20)

| new file (v2) | base | md5 | bytes |
|---|---|---|---|
| XL-IMM-FT-01-freemix.h3m | XL-IMM-01-base-freemix.h3m | 35189c4b29f946564a91fe1999bf2251 | 87197 |
| XL-IMM-FT-01-ai2teams.h3m | XL-IMM-01-ai2teams.h3m | 64beba3649e469b497d2f830e4c8efc9 | 87197 |
| XL-IMM-FT-02-7v1.h3m | XL-IMM-02-7v1.h3m | 1bc33bfd12af1de49fda5597953c8029 | 66805 |
| XL-IMM-FT-03-ai3teams.h3m | XL-IMM-03-ai3teams.h3m | 8b058a213bbb94457f5fc4573d690429 | 62088 |

**v1 → v2 (operator crash 2026-12-19 10:55, `Map file = rmg-ft-03-ai3teams.h3m`)**:
v1 placed one guarded Pandora box on a player's `players.<color>.main_town.coordinates`
tile (that coordinate is the town's tile — the TOWN OBJECT sits one tile over, so the
occupancy map missed it). The game crashed at map START (BEGIN → crash, Address
0x005C17D9 read 0x00000005, HD_CRASH_LOG.txt 10:55) for XL-IMM-FT-03, and the same
collision existed in all 4 v1 maps (red main_town tile). v2 adds `main_town`
coordinates (dilated ±1) to the occupancy map in `candidates()`; rebuilt all 4; now
no object shares any player's main_town tile. v1 broken files kept in
`/home/nick/workspace/h3m-i18n/crash-20261219-ft-towntile/*.broken`.
v2 verified by START-stage gate (gate_start_batch.py, gate97/:97): list NO_CRASH and
BEGIN → in-game map, no crash log, 4/4 (`gate-start-result.json`).

Per map, added on top of the existing XL-IMPOSSIBLE kit (difficulty 4, red=human buffed hero,
3 boosted Pandora boxes, teams):

- **A. +6 guarded Pandora boxes** ← from Desafio_Final: each has a guardian stack (3–5 creatures of
  tier ~4–6), a flavour message, 6,000–12,000 exp, 3,000–6,000 gold, some with a relic artifact
  (ids 36/98/123, the same two Desafio uses plus one more).
- **B. +8 EVENT objects (class 26, template AVZevnt0.def copied verbatim from Desafio_Final)** ←
  gold 500–2,000 / wood+ore / exp 4,000 / secondary skill (logistics lvl2) / spell (id 41) /
  creatures (ids 112, 27) / gold+exp; `affected_players` all 8, `applies_to_computer=0`,
  `cancel_after_first_visit=1` — exactly the field set Desafio_Final's own EVENT objects carry.
- **C. +3 timed_events** ← from slstuyg: "Alliance stipend I/II" (500 gold every 7 days, days 6 & 13)
  and "War chest" (2,000 gold once, day 27) — human-only, affected red only.
- **D. +6 SIGN objects (class 91, AVXsndg0.def from slstuyg/三国志)** — route/flavour hints.
- **E. +3 rumors** ← tavern rumours (from 天使的荣耀-style maps).

All additions placed on free, road-adjacent, non-water/non-rock tiles (candidates() in
build_trans.py; min 6 tiles apart). Original bases untouched.

## 3. Verification

- h3mtxt (md5 4a77b5dc) readback rc=0 for 4/4; counts: ev 8 / sign 6 / timed 3 / rumors 3 in all 4;
  difficulty 4, map_size 144; roundtrip payload byte-identical 4/4 (`build-report-ft.json`).
- Isolated load gate (Xvfb :97 + WINEPREFIX=/home/nick/.wine32-h3m-gate97, never :0/.wine32):
  positive control NEW_heroesportal_xied.h3m → CRASH (named); 4 maps → SINGLE SCENARIO list NO_CRASH
  (`gate-result.json`, `gate-shots/`). gate97 Maps emptied, Xvfb stopped.
- **Not tested**: actual in-game event/guardian behaviour (only that the map list loads without
  crash). Event messages are plain ASCII; rewards were not human-verified yet.

## Limits (honest)
- EVENT objects have no per-object editor "name" field in EventBase (name is only in the editor UI
  metadata) — our events carry message-less plain properties (the flavour text lives on the signs).
- Guardian creature ids came from Desafio_Final's own stacks (type 9/25/27/37/41/51/65/79/93/103).
- Not all learned features were transplanted: custom hero portraits, banned spells/artifacts,
  seer-hut quests, creature-bank scripting were surveyed but not added this round.
