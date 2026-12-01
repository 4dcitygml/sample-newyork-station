# Grand Central Building Data (Practice Repository)

<!-- practice-repo-template: README for the 4dcitygml demo repo
sample-newyork-station. CityGML for the Grand Central area published as a
manually reset practice environment. Not a production city deployment — a
learning ground for the tools, the proposal flow, and collaborative data upkeep. -->

Building data (CityGML) for the Grand Central Terminal area, maintained together:
anyone can propose a change with the editing tools, and the city's people look at
each proposal before it is taken in. **This is a practice repository that is
reset manually when needed** — designed for learning the editing workflows and tools
before contributing to production city data.

- **Get started (practice):** open a terminal (how:
  [Getting started, section 1](docs/getting-started.md#1-quick-start-one-command)) and paste one line.
  macOS (Terminal):
  ```
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/4dcitygml/tools/install-v1/install/citygml.sh)" -- 4dcitygml/sample-newyork-station
  ```
  Windows (PowerShell):
  ```
  & ([scriptblock]::Create((irm https://raw.githubusercontent.com/4dcitygml/tools/install-v1/install/citygml.ps1))) 4dcitygml/sample-newyork-station
  ```
  The shared editing tools are downloaded from `4dcitygml/tools`, verified, and
  connect to this city; they bring the data to your computer and send your proposal
  to the city. How to open them next time, with or without a desktop icon:
  [Getting started, section 7](docs/getting-started.md#7-next-time). The line
  installs or starts; running it again is always safe. Newer versions are offered
  inside the tools. If you installed with the starter kit before September 2026,
  run the line once more (the old installation stays in place and can be deleted).
  Step by step, including working with Git directly: [Getting started](docs/getting-started.md).
- **Practice photos:** `docs/practice-photos/` holds four facade photos of this area
  (CC0 / public domain) for practicing the Texture Editor; sources in
  [CREDITS.md](docs/practice-photos/CREDITS.md).
- **Data source & license:** see `4dcitygml.json` (`attribution` / `license`).
  NYC 3D Building Massing Model — NYC Office of Technology and Innovation
  (DoITT), NYC Open Data.
- **Building ID:** the NYC BIN is used when assigned. The upstream placeholder
  `1000000` is not treated as an identifier; those three buildings fall back to
  their unique source `gml:id` without modifying the source data.

## Viewing the data in a standalone viewer

If you just want to look at the CityGML without contributing, the free
Windows viewer **[KITModelViewer](https://www.iai.kit.edu/english/4561.php)**
by KIT (successor of the FZKViewer) opens
`citygml/da12_grand_central_area.gml` directly. The older
[FZKViewer](https://www.iai.kit.edu/english/1648.php) (development ended at
6.3) also displays it. The file has no textures, so downloading the single
GML file is enough.

To edit attributes and propose changes, use the shared editing tools (see
"Get started" above).

## Practice Environment

This repository is a sandbox for practicing the editing tools and the proposal flow
without affecting production data.

- **Every proposal is looked at:** automated checks run on each proposal, and the
  city's people look at it before it is taken into the data.
- **Manual reset:** when needed, a maintainer resets the data to its starting state
  (`baseline`); the history stays. Proposals that were taken in are undone by the reset.

## Transparency Notice

Practice proposals (issues), pull requests, and comments from the automated checks remain in the
normal public GitHub history. Collection in a separate practice-log repository is not
enabled in the current operation. Include only information that may be made public in
proposals, pull requests and comments.

---

CityGML is a standard of the Open Geospatial Consortium (OGC). This project is
not affiliated with or endorsed by OGC.
