# Max-Size 8-Player Co-op Template Set

22 templates, all **240×240** (max map size) and **8 players** (max), tuned for **2 human co-op +
6 FFA AI** with **classic win only** on every map. Seat humans on **Player1** and **Player2**
(maximally separated spawns; **Spawn-A** / **Spawn-E** on Hub, Spoke Ring, Double Ring, and Twin Isles;
**Spawn-1** / **Spawn-2** on Twin Shaft); Players 3–8 as AI. Each name reflects its **topology**.

Classic roster restores (pre-tweak / pre-rename snapshots) ship **alongside** the polished names:
**Matrix** + **Portal Frame**, **Playoff Tree** + **Twin Bracket**, and **\* Classic** siblings for
Target Core / Twin Blocks / Twin Wings.

**Balance reference:** [Portal Frame](Portal Frame.rmg.json) — flat role budgets, yellow/orange/red
connection guards (15k / 35k / 85k), rich spawn mandatory (hire 1–7 + market/tavern), wiki fairness
caps. Other templates keep their zone graphs but share that methodology via
`tools/max8/normalize_max8_to_matrix.py` (family-scaled).

```bash
python tools/max8/build_max8_neutral_packs.py   # themed location packs
python tools/max8/build_max8_bank_limits.py     # per-zone bank caps catalog
python tools/max8/normalize_max8_to_matrix.py   # Matrix economy + guards + spawn MC
python tools/max8/apply_max8_pacing_tweaks.py   # spawn profile sync + wiki caps (no budget trim)
python tools/max8/apply_max8_coop_classic.py    # classic win + co-op seats + PvE tuning
python tools/max8/apply_max8_ai_coop_ease.py    # mild AI spawn nerf + gate ×1.25 (run last)
# Full rebuild from official bases (includes normalize + Ring custom topology):
python tools/max8/rescale_max8_economy.py
# Ring fully-buffered flanks only:
python tools/max8/build_ring_buffered.py
# Bilateral twin arcs W/E (HAND_PACKAGED):
python tools/max8/build_twin_arcs.py
# Twin Shaft: co-op shaft + three AI tines; Portal@150k (HAND_PACKAGED):
python tools/max8/build_trident.py
# Spoke Ring: 32-zone 3-regular circular ladder (HAND_PACKAGED):
python tools/max8/build_prism.py
# Double Ring: 32-zone 4-regular K4 necklace (HAND_PACKAGED):
python tools/max8/build_lattice.py
# Mesh wheel (HAND_PACKAGED):
python tools/max8/build_mesh.py
# Target Core bullseye (HAND_PACKAGED):
python tools/max8/build_target_core.py
```

Audit spawn/center economy bands: `python tools/max8/analyze_economy_density.py --matrix` (writes
[`../../content/catalogs/max8_macro_audit.json`](../../content/catalogs/max8_macro_audit.json)). Authoring metadata:
[`../../content/catalogs/max8_design_meta.json`](../../content/catalogs/max8_design_meta.json).
Location-theme inventory: `python tools/max8/inventory_max8_locations.py` (writes
[`../../content/catalogs/max8_location_inventory.json`](../../content/catalogs/max8_location_inventory.json)).
Fairness caps: [`../../content/catalogs/max8_wiki_fairness_caps.json`](../../content/catalogs/max8_wiki_fairness_caps.json).

After rewire, pools must stay on **Expanse engine SIDs** (never `content_pool_max8_*`). Fill roads
after topology edits: `python tools/max8/fill_max8_roads.py`. PNG previews:
`python tools/preview/render_preview.py content/templates/max8`.

All 22 **PASS** `python tools/validate/validate_rmg.py content/templates/max8`.

| Template | Base (size) | Topology |
|---|---|---|
| **Ring** | Diamond (144, rewired) | Fully buffered ring — every spawn CW+CCW flanks; typed prizes (Magic/Connector/Deep); hard AI exits (32 zones) |
| **Spoke Ring** | Ring (240, rewired) | Circular ladder — private Buffer leaves + inner typed ring + spokes; no rival Buffer hop-2 (32 zones / 40 Direct) |
| **Double Ring** | Ring (240, rewired) | 4-regular K4 necklace — Spoke Ring + sector diagonals; every zone degree 4 (32 zones) |
| **Mesh** | Star (240, rewired) | Mesh wheel: private Low rays + Mid octagon + Deep→Hub Portals (29 zones); min hops ≥4 |
| **Star** | Ikarus (160, rewired → hand) | Max-hop star: Spawn → Outer → Inner → `Center` (25 zones) |
| **Web** | Ikarus (160, deepened) | Dual-rim web: Treasure + Inner axes (25 zones) |
| **Twin Fans** | Boomerang (144, rewired) | Mirrored twin wings; Elbow-W/E gate `Center` (19 zones) |
| **Target Core** | Spider (208) | Concentric bullseye: private Spawn→Treasure rays + 4 Buffer gates into SuperTreasure tips; Buffer square (24 zones) |
| **Target Core Classic** | Spider (208) | Pre-polish bullseye restore (HEAD snapshot alongside Target Core) |
| **Twin Bracket** | Expanse (192) | Twin Bracket: dual 4-seat brackets into Mid→Final; private Leaf + Low per seat (27 zones, min hops 4) |
| **Playoff Tree** | Expanse (192) | Classic playoff 8→4→2→1 restore (23 zones; pre–equal-seat Twin Bracket) |
| **Hub** | OctoJebus (240, rewired) | Dense equal-ray star: 8 identical WarCamp Spawn→Inner seats + 5 Tip→Gate fillers (outpost/treasure) → fat `Center` (27 zones) |
| **Triple Hub** | hand lattice (240) | West/East 3×3 + lean Mid 2-row (hub-adjacent P1/P2) + Gate-W/M/E; triangle Portals Gate↔Gate @ 150k (27 zones) |
| **Twin Wings** | Twin Fans (rewired) | Twin butterfly lobes; 4 mirrored random-pool interior zones; Portal Treasure-B↔H (150k) (24 zones) |
| **Twin Wings Classic** | Twin Fans (rewired) | Pre-portal / pre-leaf-cut butterfly restore |
| **Twin Blocks** | Twin Fans (rewired) | Twin 4×4 blocks with typed mids (Might/Magic/Side/Outer/Connector); 4 random-pool interiors; Portal Treasure-N↔R (150k) (32 zones) |
| **Twin Blocks Classic** | Twin Fans (rewired) | Pre-portal / pre-leaf-cut dumbbell restore |
| **Twin Loop** | Twin Fans (rewired) | Twin Loop racetrack: N/S Buffer gates → Hub → Magic-W/Might-E tips; dual Portals close the loop @ 150k (24 zones) |
| **Portal Frame** | hand lattice (240) | Portal frame lattice — diversified A/B themes + C schools; private C→Center portals; controlled A↔C bridges |
| **Matrix** | hand lattice (240) | Classic 5×5 lattice restore (pre–Portal Frame hop/theme polish) |
| **Twin Arcs** | hand lattice (240) | Bilateral twin arcs W/E — private Low leaves + private outer Mid; Rim mid-arc; Deep→Final Portals 240k (29 zones) |
| **Twin Shaft** | hand lattice (240) | Co-op shaft Portal Gate-W↔E @150k; mirrored spines; Deep mesh; matched tine leaves Might/Magic/Side ×2 (28 zones) |

All maps share the same co-op rules shell via `tools/max8/apply_max8_coop_classic.py` (classic win,
PvE guard multiplier 0.85, diplomacy −0.5, antipodal Player1/Player2 assignment), then
`tools/max8/apply_max8_ai_coop_ease.py`: AI (P3–P8) spawn budgets at **60–80%** of human (closer hop
to P1/P2 → leaner), near/mid/far AI mandatory kits (curios / low hires; fewer mines), and connection
`guardValue` **×1.25** (15k→18750, 35k→43750, 50k→62500, 85k→106250, 150k→187500). Re-run the ease pass after
any HAND_PACKAGED rebuild.

Twin-wing Twin Fans: `python tools/max8/build_wings.py` (also via `rework_max8_variants.py`). Regenerate Hub max-hop star:
`python tools/max8/build_hub_arms.py`. Star max-hop chains: `python tools/max8/build_star.py`. Web dual rims: `python tools/max8/build_web.py`. Twin Isles set (Twin Wings / Twin Blocks / Twin Loop):
`python tools/max8/build_twins_set.py`. Triple Hub: `python tools/max8/build_triad.py`.
Twin Shaft: `python tools/max8/build_trident.py`.
Spoke Ring circular ladder: `python tools/max8/build_prism.py`.
Double Ring 4-regular necklace: `python tools/max8/build_lattice.py`.
Mesh wheel rebuild: `python tools/max8/build_mesh.py`.

**Diversity:** Distinct zone graphs across the max8 set. Topologies: ring, ring ladder (3-regular
ladder), double ring (4-regular K4 necklace), mesh, star, web,
twin fans, bullseye, playoff tree, spoke hub, triple hub,
twin-isle twin wings/twin blocks/twin loop, and the **Portal Frame** 5×5 lattice.

**Neutral content:** each mid-map neutral zone (Treasure, Buffer, Connector, SuperTreasure leg) gets a
**themed location** mandatory pack from [`../../content/catalogs/max8_neutral_packs.json`](../../content/catalogs/max8_neutral_packs.json).
Packs group objects into cohesive settings (ArcaneSanctuary, WarCamp, TradePost, MiningOutpost, HeroShrine)
with biome-matched banks, altars, dwellings, mines, weekly storages, and power-ups. Assignment is
biome-aware via `tools/max8/diversify_max8_neutrals.py`; peer zones stay value-balanced. Procedural fill must
reuse **engine-known** pool SIDs (Expanse / official families) — never invent `content_pool_max8_*`
(breaks MapGen; see `docs/LESSONS_LEARNED.md`). **Per-zone bank caps** (`maxCount: 1` per bank type)
come from [`../../content/catalogs/max8_bank_limits.json`](../../content/catalogs/max8_bank_limits.json). Center/hub zones get a themed
refresh; **Hub** uses the full official OctoJebus center grid via `centerOverrides`.
**Portal Frame** is hand-packaged (`tools/max8/build_matrix_map.py`) — A-N packs match Spawn-N biome/faction;
C-1..4 are Nightshade/Daylight/Primal/Arcane school packs. **Triple Hub** is hand-packaged
(`tools/max8/build_triad.py`) — West/East 3×3 + lean Mid 2-row (27 zones); A-home flanks;
schools Nightshade/Daylight/Arcane.
Nightshade/Daylight/Primal/Arcane schools; Hub-W/M/E behind procedural random-pool Gate-W/M/E; triangle Portals
Gate↔Gate @ 150k. **Twin Bracket** is hand-packaged
(`tools/max8/build_bracket.py`) — dual brackets with private Leaf farm + private Low→Mid per seat (27 zones). **Hub** is hand-packaged (`tools/max8/build_hub_arms.py`) —
dense equal-ray star (8 identical WarCamp Spawn→Inner seats + 5 Tip→Gate fillers outpost/treasure → Center). **Star** is hand-packaged
(`tools/max8/build_star.py`) — Spawn → Outer → Inner → Center (25 zones) with Yellow/Orange/Red guards.
**Web** is hand-packaged (`tools/max8/build_web.py`) — Treasure-1..8 ring + Inner-1..8 axes rim; guards escalate inward Yellow/Orange/Scarlet/Red.
**Twin Arcs** is hand-packaged (`tools/max8/build_twin_arcs.py`) — Rim and Mid payloads are fully
procedural from official Expanse pools; WarCamp west / utility east Lows; ArcaneSanctuary Deeps;
Final center prize. Hand-mutated for private Low/outer-Mid leaves (rebuild resets isolation).
**Twin Shaft** is hand-packaged (`tools/max8/build_trident.py`) — co-op shaft with Portal@150k;
three AI tines with matched typed leaves (Might / Magic / Side ×2 seats each).
**Spoke Ring** is hand-packaged (`tools/max8/build_prism.py`) — circular ladder with private
outer Buffer leaves (hand-cut rival Buffer hop-2; rebuild restores shared buffers); inner typed
lean/rich ring + spokes; single `AbandonedOutpost` per neutral; unique themed packs via
`ring_neutral_diversity.py`.
**Double Ring** is hand-packaged (`tools/max8/build_lattice.py`) — Spoke Ring + sector diagonals
(Spawn↔rich typed, Buffer↔lean typed); every zone degree 4 (64 Direct).
**Mesh** is hand-packaged (`tools/max8/build_mesh.py`) — private Low rays + Mid
octagon + Deep crown Portals into Hub (29 zones); no crossing mid-chords; min rival hops ≥4.
Do **not** run `diversify_max8_neutrals.py`, `rewire_max8_pools.py`, or
`normalize_max8_to_matrix.py` on Portal Frame / Twin Bracket / Hub / Ring / Triple Hub / Twin Arcs / Twin Shaft / Star / Web / Spoke Ring / Double Ring / Mesh (HAND_PACKAGED).
Near-dupe check: `python tools/max8/topology_fingerprint.py content/templates/max8`.

**Co-op fairness:** see [`../../docs/oe/coop-fairness-review.md`](../../docs/oe/coop-fairness-review.md).

## Player picker guide (macro tier + co-op)

All maps: **classic win**, **co-op tier A**. Ally Player1 + Player2; seat six AI on Player3–8.

| Template | Macro tier | Contact | Co-op seats |
|---|---|---|---|
| **Ring** | Lean | Slow | P1/P2 antipodal (auto) |
| **Spoke Ring** | Lean | Slow | P1/P2 on Spawn-A / Spawn-E |
| **Double Ring** | Lean | Medium | P1/P2 on Spawn-A / Spawn-E |
| **Mesh** | Standard | Slow | P1/P2 on Spawn-A / Spawn-E |
| **Star** | Lean | Slow | P1/P2 on Spawn-A / Spawn-E |
| **Web** | Lean | Slow | P1/P2 antipodal (auto) |
| **Twin Fans** | Dense | Medium | P1/P2 antipodal (auto) |
| **Target Core** | Dense | Medium | P1/P2 antipodal (auto) |
| **Twin Bracket** | Standard | Medium | P1/P2 on Spawn-1 / Spawn-8 |
| **Hub** | Standard | Slow | P1/P2 on Spawn-A / Spawn-E |
| **Triple Hub** | Standard | Slow | P1/P2 on W-S1 / E-S2 (triangle portals) |
| **Twin Wings** | Standard | Slow | P1/P2 on Spawn-A / Spawn-E (portal) |
| **Twin Blocks** | Standard | Slow | P1/P2 on Spawn-A / Spawn-E (portal) |
| **Twin Loop** | Standard | Slow | P1/P2 on Spawn-A / Spawn-E (dual portal) |
| **Portal Frame** | Standard | Medium | P1/P2 antipodal (Spawn-1 / Spawn-2) |
| **Twin Arcs** | Standard | Slow | P1/P2 on Spawn-1 / Spawn-8 (opposite arcs) |
| **Twin Shaft** | Standard | Slow | P1/P2 on Spawn-1 / Spawn-2 (Portal@150k) |

Lobby: pick any max8 template → seat two humans on Player1/Player2 → ally them → six AI on 3–8.

### Preview legend

Sidecar `.png` previews: **green** discs = spawn order (1 = Player1 seat, 2 = Player2 seat);
bronze + swords = Might arms; violet + gem = Magic / Deep arms; outpost = Outer / HeroShrine;
blue **H** = hub / hold city.

## Pacing families (Matrix-scaled)

Topology unchanged; economy uses Matrix role ladder × family factor (flat budgets, `*PerArea` = 0):

| Family | Templates | Factor | Spawn GCV target |
|---|---|---:|---:|
| **Lean** | Ring, Spoke Ring, Double Ring, Web, Star | 0.75× | ~338k |
| **Standard** | Mesh, Twin Bracket, Hub, Triple Hub, Twin Wings, Twin Blocks, Twin Loop, Portal Frame, Twin Arcs, Twin Shaft | 1.0× | 450k |
| **Dense** | Target Core, Twin Fans | 1.25× | ~563k |

Matrix role ladder (× factor): Spawn 450k → mid/Treasure 550k → junction/Connector 650k →
deep/SuperTreasure 900k → Center 1.0M. Base guards banded **15k / 35k / 85k** (`wi` 0.15), then
`apply_max8_ai_coop_ease.py` raises connection gates **×1.25**. Mid neutrals
use `AbandonedOutpost` (not City); human spawns carry City + Matrix spawn MC; AI spawns use lean
near/mid/far kits from `apply_max8_ai_coop_ease.py`.

**Win conditions (all 17):** `classic` only — no hold-city, no lost-start-city, no encounter holes.
Applied by `tools/max8/apply_max8_coop_classic.py`.

- **Portal Frame** — portal-frame lattice (25 zones); diversified A/B location themes; yellow 15K / orange 35K Direct; red 85K Portals into Center
- **Triple Hub** — West/East 3×3 + lean Mid 2-row + Gate-W/M/E (27 zones); co-op P1/P2 sit
  hub-adjacent on the south slot; Mid is seat-matched (P5/P6 only, no orphan Hub leaves);
  yellow 15K / orange 35K Direct inside blocks; triangle Portals Gate-W↔Gate-M↔Gate-E at **150k**;
  Gate payloads are fully procedural from official connector pools.
  Regenerate: `python tools/max8/build_triad.py`.
- **Twin Bracket** — dual 4-seat brackets into Mid→Final; every seat has private Leaf farm + private Low→Mid (27 zones);
  paths for bracket pairs (no rival Direct on Low); steeper Mid/Final guards; red Portals 195k into
  Final. Scaffold: `python tools/max8/build_bracket.py` then hand-isolation + `apply_max8_coop_classic`.
- **Twin Arcs** — bilateral twin arcs W/E (29 zones); private Low leaves + private outer Mid;
  Rim mid-arc gates; Deep→Final Portals 240k; economy ladder
  Spawn 450k → Rim 500k → Low 550k → Mid 650k → Deep 900k → Final 1.0M. Scaffold with
  `python tools/max8/build_twin_arcs.py` then hand-isolation + `apply_max8_coop_classic`
  (rebuild alone restores shared Low/Mid bridges).
- **Twin Shaft** — co-op shaft Spawn-1/2 (28 zones); Portal Gate-W↔Gate-E @ **150k**;
  mirrored Buffer→Might→Magic spines into Center; Deep-1/2/3 shields mesh; three AI tines
  with matched typed leaves (Might×2 / Magic×2 / Side×2, Spawn→Leaf→Deep).
  Regenerate: `python tools/max8/build_trident.py`.
- **Spoke Ring** — circular ladder (32 zones / 40 Direct); private Buffer per spawn (no rival
  Buffer hop-2) + inner typed lean/rich ring + spokes; inner/spoke guards raised. Scaffold:
  `python tools/max8/build_prism.py` then hand-cut Buffer↔next-Spawn links.
- **Double Ring** — Spoke Ring + sector diagonals (32 zones / 64 Direct); every zone degree 4.
  Regenerate: `python tools/max8/build_lattice.py`.
- **Twin Isles (Twin Wings / Twin Blocks / Twin Loop)** — two disconnected 4-player
  figures (Twin Wings/Twin Loop 24 zones, Twin Blocks 32); yellow 15K leaves, orange 35K into Hub; West↔East only via Portal(s)
  at **150k**. Regenerate: `python tools/max8/build_twins_set.py`.

Spawn content (all non-Matrix via normalize + spawn profile):

- **Mandatory per spawn:** watchtower, wood/ore mines, `random_hire_1`–`7`, market, tavern, mana well,
  storage_wood, common item.
- Utopia-tier / unfair objects capped by role (`max8_wiki_fairness_caps.json`): utopia / mirage /
  wind_rose / black_tower banned on spawn; utopia allowed on deep/center only.
- Each **bank type** capped at 1 per zone (spawn and neutral).
- Hub additionally drops mandatory spawn utopia SIDs; Center keeps OctoJebus multi-city layout.

**Deploy:** [`../../docs/install.md`](../../docs/install.md). Smoke-test in-game after deploy.
