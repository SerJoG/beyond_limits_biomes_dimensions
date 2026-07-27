---
name: "Feature request (Dimension) \U0001F3A8"
about: Suggest a new dimension.
title: "[Feature] [Dimension]"
labels: Dimension, feature, ui/ux
assignees: SerJoG

---

### 🎯 Objective
*Describe the environmental goal. What is the "vibe," climate, or aesthetic purpose of this biome/dimension? (e.g., "A frozen wasteland dimension with low gravity"). Focus on the artistic and atmospheric intent.*

### 🖼️ Visual References & Palette
*Describe or link to references. What colors should be used for the sky, fog? Should the terrain shape (hills, islands, flatlands) match a specific style? (Drag and drop concept art or palette references here)*
*   **Sky Color:**
*   **Fog Color (if all dimension is foggy otherwise use it in biomes):**
*   **Portal details: block to make it, color of the portal, if is buildable or only found around.**
*   **Other:**
*   **Biome 1: Reference to issue regarding mob, DON'T write here about it.**
*   **Biome N: Same as above (Suggested multiple biomes).**

---

## DEVELOPMENT ONLY (DON'T WRITE BELOW THIS)

### 🛠️ Tasks
- [ ] **Data-Gen & JSONs:** Create the biome registry JSON file defining climate, effects, and ambient sounds.
- [ ] **Features & Decoration:** Define configured and placed features (custom trees, vegetation, grass, unique ores).
- [ ] **Dimension Configuration:** (If applicable) Create the `dimension` and `dimension_type` JSON files (handling day/night cycle, light limits, gravity, and sky effects).
- [ ] **Portal / Access Mechanic:** Set up the portal block, portal trigger item, or custom teleportation code.
- [ ] **Ambient Atmosphere:** Configure ambient loop sounds, additions, particles, or custom background music.
- [ ] **Integration Testing:** Ensure the biome successfully injects into the world generator (via TerraBlender, custom noise settings, or dimension world presets).

### ✅ Acceptance Criteria
- [ ] The biome/dimension generates naturally (or is consistently reachable via the intended portal/mechanic).
- [ ] Atmospheric colors (sky, fog, water, grass) blend and render as intended without visual harshness.
- [ ] Custom trees, plants, and structures spawn without floating in the air or generating cut-off/corrupted.
- [ ] Your custom species (mobs) spawn at the intended rate and density.
- [ ] Traveling through the portal or loading chunks in the dimension does not cause severe client-side FPS drops or server-side TPS lag.

### 🔗 Resources & References
- **Target System:** (e.g., Overworld Biome, Custom Dimension, Custom Sky Renderer)
- **Generation Method:** (e.g., JSON Datapack Worldgen, TerraBlender API, Custom Chunk Generator)
- **Version:** Minecraft 1.21.1 (NeoForge)

---

## ✅ General Definition of Done (DoD)

### 🎨 Visual Integrity
- [ ] **Smooth Transitions:** Biome colors (grass and foliage) transition smoothly into neighboring biomes without jarring, pixelated borders.
- [ ] **No Visual Glitches:** Custom fog, skyboxes, and portal animations do not flicker, overlap awkwardly, or break when changing render distances.
- [ ] **Side Safety:** All visual elements—such as custom sky renderers, particle visual effects, and client-side ambient sounds—are kept strictly on the **Client** class to prevent dedicated server crashes.

### ⚙️ Technical Quality
- [ ] **Performance & Optimization:** World generation is optimized. Feature generation (especially trees or large structures) does not cause "cascading lag" or freeze the server thread during chunk loading.
- [ ] **Tag Compatibility:** The biome is properly tagged (using Minecraft, NeoForge, or custom tags) so other systems and mods recognize its climate type (e.g., `#minecraft:is_forest`, `#minecolonies:is_cold`).
- [ ] **Clean Data Structure:** Registry files follow strict lowercase naming conventions without spaces or special characters.

### 📖 Documentation & Maintenance
- [ ] **Organization:** All worldgen data files are correctly organized in your resources directory under:
    * `data/<modid>/worldgen/biome/`
    * `data/<modid>/worldgen/configured_feature/`
    * `data/<modid>/worldgen/placed_feature/`
    * `data/<modid>/dimension/` and `data/<modid>/dimension_type/` (if implementing a dimension)
- [ ] **Comments & Documentation:** If custom Java code was used for noise parameters, portal teleporters, or custom surface rules, it is well-commented so it remains easy to maintain.
