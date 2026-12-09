# Dronich Valkyrie XL9 dive

A lawful dwarven Valkyrie (`val-dwa-law-fem`) entry built on the published Valkyrie
([tabt/nethacker@72dd9b52](https://github.com/tabt/nethacker/tree/72dd9b522e45d91c4cfe28a534079ed9b90e2ea4)).
It keeps the parent's engine, food, prayer and health logic and its upstream source and licenses. It changes
when the Valkyrie leaves her early experience grind for the dig-down dive:

- The dive starts at experience level 9 instead of 7 (`dive_logic._role_grind_over` and `dive_logic.DIVE_XL`).
- The dive starts only at 90% of maximum HP or more (`dive_logic.DIVE_START_HP` 0.9).

Measured on paired fresh dungeons with the pinned arena (progress is the judge's mean progression):

| Comparison | Games | This entry | Other | Difference (95% interval) |
|---|---|---|---|---|
| XL-7 speed-descent parent | 1,024 | 0.4257 | 0.4002 | +0.0255 |
| tabt/nethacker@72dd9b52 | 512 | 0.4358 | 0.4203 | +0.0155 (+0.003 to +0.029) |

Ideas measured and rejected around this entry (no change kept): diving at XL 10, earlier dive turn limits, other
grind levels, prayer and hunger timing, and eating carried food while resting on Elbereth.

# nethack

A NetHack 3.6.6 bot for [NetHackers](https://nethackers.dunnolab.ai/).

The repository root is the solution: `bot.py` exposes `make_agent()` (the hub's verifier scores the repo root).

- `nhbot/` — the main engine, an AutoAscend descendant forked from daglar-dragomirov/nethacker's `pf_s25p`
  (vkurenkov's "jawfish" s25 line); MIT, see `LICENSE`.
- `pf_hg/`, `pf_hh/`, `pf_pa/`, `pf_v35/`, `pf_v25/` — specialist engines from the same lineage, routed per identity
  in `bot.py` (Healers, Samurai), as in daglar-dragomirov/nethacker@e29eb82 (`pf_pa`, `pf_v25`: no longer routed).
- `roles.py` — per-identity overrides of engine settings.
- `tools/` — evaluation helpers (not used by the bot): `sweep.py` (official `nethackers eval` over identities),
  `devrun.py` (native or in-container runs on held-out seeds with death diagnostics), `devcmp.py` (paired A/B
  comparison), `bands.py`, `summary.py`. They write to a workspace outside the repo (`$NH_WORK`, default: the
  repo's parent directory).

Changes over the parent engines are listed in `CHANGES.md`.
