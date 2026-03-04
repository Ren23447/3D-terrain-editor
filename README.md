# 3D Terrain / Map Editor (Single-File HTML)

A Unity-style **3D terrain and map editor** that runs **entirely inside one HTML file**. No install, no build tools—just open the file and edit your world. Sculpt terrain, add tiles, place nature assets, primitives, water, and even load custom GLB models from a URL. Export your map as JS and load it back anytime.

**Made by:** Ren23447 (Ren Hatsune yayuri)

---

## Features
- **Terrain sculpting** (Shift + Click)
  - Raise / Lower / Flatten
- **Tile-based terrain expansion**
  - Add adjacent terrain tiles
- **Nature placement**
  - Tree (animated), Grass, Rock, Water (wave simulation)
- **Shape placement**
  - Cube, Sphere, Cone, Cylinder
- **Custom model placement**
  - Load a `.glb` from a URL and place it
- **Object editing**
  - Select objects and use gizmos to Move / Rotate / Scale
  - Property panel for position, rotation, scale, and color (for primitives)
- **Export / Import**
  - Export generated JS code to recreate the terrain + placed objects
  - Load map from a file or by pasting exported code

---

## How to Run
1. Download/open the `.html` file.
2. Double-click it to open in your browser.

> Note: Some browsers may restrict loading external models when opened as a local file.  
> If models don’t load, try another browser or allow file/network access in your browser settings.

---

## Controls
- **Terrain / Nature / Shapes / Custom placement:** `Shift + Left Click`
- **Select/Edit Object:** `Left Click` (when Select tool is active)
- **Rotate camera:** `Left Click + Drag`
- **Pan camera:** `Right Click + Drag`
- **Zoom:** `Scroll`

---

## Exporting / Loading Maps
### Export
- Click **Export Map JS**
- Copy the generated code or download it as a `.js` file

### Load
- **Load Map from File**: pick your exported `.js` / `.txt`
- **Load Map from Paste**: paste previously exported code

---

## Credits / Tech
- Built with **Three.js** (CDN import map) + addons:
  - OrbitControls, TransformControls, GLTFLoader, SkeletonUtils

---

## Author
**Ren23447** / **Ren Hatsune yayuri**
