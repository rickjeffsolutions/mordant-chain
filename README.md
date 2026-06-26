# MordantChain
> Textile dye compliance software that tracks mordant chemicals, calculates wastewater heavy metal loads, and generates NPDES permit reports.

MordantChain is an early-stage prototype aimed at dye houses and textile manufacturers that need to stay on top of chemical discharge compliance. It focuses on the specific problem of mapping mordant and dye inputs to their downstream wastewater impact before a permit deadline or regulatory audit arrives.

## Features
- Track metallic salts, tannins, and synthetic mordants moving through the dye house
- Map color batch recipes to a full chemical fingerprint
- Calculate running heavy metal loads (chromium, copper, and related compounds) in wastewater output
- Alert when a dye substitution would push a regulated metal past permit thresholds
- Generate NPDES discharge compliance reports on a per-cycle basis
- Surface relevant EU textile sustainability directive requirements alongside domestic permit data

## Integrations
None yet.

## Architecture
The project is a single-application prototype with a data model built around batch recipes, chemical inventories, and permit threshold rules. Business logic for load calculations and threshold checks lives alongside a basic reporting layer. No external services, message queues, or production databases are wired up at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT