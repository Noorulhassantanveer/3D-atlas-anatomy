# Atlas 3D — Anatomy Prototype 0.4.0

## Build 04 — Dual Visual Modes

This release prepares the Atlas 3D interface for two visual presentation modes:

- Realistic presentation mode.
- Educational colour-coded presentation mode.
- Responsive interface for Android and desktop.
- Three.js module import map for browser module resolution.
- Existing anatomy library and 206-entry skeleton inventory retained.

## Existing anatomy inventory

- Conventional adult 206-bone inventory (80 axial + 126 appendicular).
- Separate records for paired bones and phalanges.
- Individual selectable and hideable inventory entries.
- Dedicated Complete skeleton navigation category.
- Anatomical region, overview, study facts and clinical notes.
- Searchable inventory and structure inspector.

## Run locally

Serve this directory over HTTP:

```bash
python -m http.server 8000
```

Open http://localhost:8000.

The application uses the Three.js module from jsDelivr. Internet access is required to load that dependency.

## Android and desktop

The responsive Progressive Web App can be installed from a secure HTTPS deployment using a supported browser.

A distributable Android APK requires packaging, signing and device testing, for example using Capacitor.

## Model accuracy statement

The 206-entry inventory is represented individually, but the current bone meshes remain schematic placeholders. The two visual modes are presentation options, not separate validated anatomical model datasets.

This prototype is not intended for diagnosis, surgery, procedural planning or clinical decision-making.

## Production work required

- Integrate rights-cleared, expert-reviewed, individually segmented GLB/glTF anatomical models.
- Validate all 206 bones, orientation, dimensions and articulations.
- Add anatomical landmarks, foramina, fossae, processes and attachment sites.
- Add source citations and asset licences.
- Complete accessibility, performance optimisation and automated quality assurance.

## Build version

Atlas 3D Build 04 — 0.4.0