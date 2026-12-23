# Starfield Harbinger: scope (seeded 2026-12-21)

## Rulings (marth)
- Starfield gets its own Harbinger, with its own folder and its own public GitHub repo.
- Clients use it only through its published API and releases: Living Starfield, Starfield MFO.
- Built on our own MIT CommonLib line for Starfield (its own repo). Never CommonLibSF or any GPL code.
- IAUS (utility AI) belongs to the Starfield family from the start. As in MFO's plan it will take over more than choosing actions: pathfinding, movement, line of sight and the rest are in scope, not left to the engine. Where it lives (Harbinger or the client) is settled by the assessment below.
- Timing: further out than the loot fix and Living Starfield's first milestone. Planning only for now.

## Inherited rules
- Harbinger's design for Skyrim is the model: facets, ranked claims, claim lifetime, release returns control to the actor's own AI. See `../ai-package-management-framework` (README, Docs/GUIDE.md, Docs/FACETS.md, Docs/CHANNEL-MAP.md).
- Same working rules as MFO: tiers, Opus reviews, engineering principles.
- Native first; every update save safe; field target is Proton on the desktop.
- Exact-version gates: refuse any game build whose addresses were not verified.

## Planned facet: environment (live world query)
- marth, 2026-12-23: a runtime service that asks the loaded world, on the main thread with cached results: ground height and surface under a point, a ray against the collision world, navmesh reachability between two points, and the room and doorways around a point.
- It is the in-game twin of the offline site extractor being built for Living Starfield (shared skill `site-extract`), sharing its engine-neutral rules, so it sees what is actually loaded: mod changes, generated sites and player-built outposts.
- First client: Living Starfield, for placing site exteriors on real ground. Model: MFO's Skyrim calls (`SolidRayNow`, `GroundAtNow`, `PointSeenNow`, `NavWalk`). Skyrim Harbinger gets the same facet (MFO's side).
- Engine work, tier A: Starfield's collision ray and ground calls are found and verified before use.

## First task (not started)
1. Assessment, with Starfield MFO: which facets Skyrim's Harbinger has, which of them Starfield MFO and Living Starfield need, what Starfield adds (gunfire and powers, ships and crew, outposts, zero gravity), and which engine seats each would need. `Docs/ASSESSMENT.md`.
