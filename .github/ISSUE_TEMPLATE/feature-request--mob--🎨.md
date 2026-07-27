---
name: "Feature request (Mob) \U0001F3A8"
about: Suggest a new mob.
title: "[Feature] [Mobs]"
labels: feature, Mob, ui/ux
assignees: SerJoG

---

### 🎯 Objective
*Describe the behavioral and aesthetic goal. What is the "vibe," temperament, or role of this mob in the world? (e.g., "A timid, bioluminescent forest creature that scurries away when approached" or "A bulky, aggressive golem guarding ancient ruins"). Focus on the artistic, thematic, and behavioral intent.*

### 🖼️ Visual References & Palette
*Describe or link to references. What colors should be used for the texture? What is the general physical form (e.g., humanoid, quadruped, insectoid)? Should the animations feel fluid, jerky, heavy, or floaty? (Drag and drop concept art, models, or texture palettes here)*
*   **Primary Texture Colors:**
*   **Emission/Glow Colors (if any):**
*   **Key Animation States Needed:** (e.g., Idle, Walk, Attack, Death)
*   **Other:**
*   **Biome 1: Reference to issue regarding biome/dimension, DON'T write here about it.**
*   **Biome N: Same as above if on more than a single biome.**

---

## DEVELOPMENT ONLY (DON'T WRITE BELOW THIS)

### 🛠️ Tasks
- [ ] **Asset Creation:** Create the 3D model (.json/.bbmodel) and texture (.png) in Blockbench.
- [ ] **Registration & Attributes:** Register the `EntityType` in your code and define its base attributes (health, attack damage, movement speed, follow range).
- [ ] **AI & Behavior:** Implement the mob's AI goals (e.g., wander, panic, target players, avoid water, custom behaviors).
- [ ] **Animations & Rendering:** (If applicable) Set up state-mapping or keyframe animations (via GeckoLib or vanilla entity renderer).
- [ ] **Audio & Effects:** Register and apply custom sound events (ambient, hurt, death, step) and particles.
- [ ] **Spawn Rules:** Define spawning requirements (light level, block type, biome tags) using NeoForge’s biome modifier system.
- [ ] **Integration Testing:** Verify in-game behavior, collision boxes, and interaction with other entities.

### ✅ Acceptance Criteria
- [ ] The mob renders correctly in-game without missing textures (black/pink boxes) or broken model parts.
- [ ] The entity can be successfully spawned using its spawn egg, a spawner, or `/summon` commands.
- [ ] All required animations (idle, moving, custom actions) trigger naturally and transition smoothly.
- [ ] AI goals behave as intended (e.g., pathfinds around obstacles correctly, reacts appropriately to targets).
- [ ] Custom sounds and particles trigger during corresponding events (step, damage, death, idle).

### 🔗 Resources & References
- **Target System:** (e.g., Passive Herbivore, Hostile Raider, Ambient Insect, Boss)
- **Model Format:** (e.g., GeckoLib Animated Model, Vanilla Java Model, Bedrock Entity)
- **Version:** Minecraft 1.21.1 (NeoForge)

---

## ✅ General Definition of Done (DoD)

### 🎨 Visual Integrity
- [ ] **Consistency:** The pixel density (e.g., 16x16) and shading style of the texture match vanilla Minecraft or the mod's specific art style.
- [ ] **No Glitches:** No Z-fighting (flickering textures), overlapping joints, or broken "bone" pivots during animations.
- [ ] **Side Safety:** All rendering code, custom models, and client-side animation controllers are kept strictly on the **Client** class to prevent dedicated server crashes.

### ⚙️ Technical Quality
- [ ] **Performance & Optimization:** The model has a reasonable polygon/cube count, and custom AI ticks do not cause noticeable memory leaks or server-side TPS drops.
- [ ] **Collision & Hitbox:** The entity's bounding box and eye-height align precisely with its physical model to ensure fair combat and interaction.
- [ ] **Clean Code:** Registry names follow standard naming conventions (lowercase, using underscores, no spaces).

### 📖 Documentation & Maintenance
- [ ] **Organization:** All entity files are correctly placed in your resources directory under:
  * `assets/<modid>/models/entity/`
  * `assets/<modid>/textures/entity/`
  * `assets/<modid>/sounds/`
  * `data/<modid>/neoforge/biome_modifier/` (if using biome modifiers for spawning)
- [ ] **Comments & Documentation:** Complex custom AI pathfinding goals or network packet handling are well-commented for future reference.
