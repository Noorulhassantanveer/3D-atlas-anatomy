# Atlas 3D — Anatomy Prototype 0.3: 206-Bone Inventory

## Added in this milestone
- Complete conventional adult 206-bone inventory (80 axial + 126 appendicular)
- Separate records for each paired bone and each phalanx
- Independent selectable/hideable 3D placeholder object for every inventory entry
- Dedicated **Complete skeleton** navigation category
- Anatomical region, overview, key study facts and clinical note for every bone
- Searchable inventory with individual structure inspector

## Run
Serve this directory over HTTP:
```bash
python -m http.server 8000
```
Open `http://localhost:8000`.

## Android and desktop
The responsive PWA can be installed from a secure HTTPS deployment using a supported browser's install option. A store-distributable APK requires packaging/signing (for example, with Capacitor) and device testing.

## Important model accuracy statement
The inventory and object IDs are individually represented, but the generated bone meshes are schematic placeholders, not anatomically accurate 3D reconstructions. They do not yet reproduce every contour, foramen, articular surface, muscle attachment, variant or spatial relationship. Do not use for diagnosis, surgery, procedural planning or clinical decisions.

## Production work still required
- Replace placeholder meshes with rights-cleared, expert-reviewed, individually segmented GLB/glTF bone models.
- Validate all 206 objects, orientation, dimensions and articulations against authoritative anatomical references.
- Add clickable landmarks, foramina, fossae, processes and attachment sites as sub-structures.
- Add source citations, asset licenses, accessibility, performance optimization and automated QA.
