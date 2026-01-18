# Browser-Playable GrandChase-Style Action RPG  
## Full Technical Roadmap (Web) — Sequential Tasks with Clear Specs & Definition of Done

---

## 0) Global Non-Negotiable Requirements

### 0.1 Browser Compatibility
**Targets**
- Chrome (latest)
- Edge (latest)
- Firefox (latest)
- Safari (latest, macOS)

**Requirements**
- Keyboard + mouse support
- Gamepad support (standard mapping)
- WebGL2 preferred, WebGL1 fallback
- Explicit error screen if unsupported
- Audio unlocked only after user gesture

**Definition of Done**
- Smoke tests pass on all browsers with recorded versions
- Unsupported environments show actionable error screen

---

### 0.2 Performance Budgets
**Hard Targets**
- 60 FPS average
- Frame time:  
  - Avg ≤ 16.7ms  
  - 95th percentile ≤ 22ms
- Initial load ≤ 20s (25 Mbps)
- Subsequent loads ≤ 5s (cached)
- Peak JS heap ≤ 500MB

**Definition of Done**
- Automated performance report generated in CI
- All metrics within budget on reference machine

---

### 0.3 Input Responsiveness
- Input → action visible ≤ 80ms (median)
- Jump buffer: 150ms
- Coyote time: 100ms
- Dodge invuln window: 120ms

**Definition of Done**
- Telemetry confirms latency targets met

---

## 1) Project Roadmap (Sequential)

---

## Milestone 1 — Foundations

### Task 1.1 — Monorepo & Build System
**Specs**
/client (TypeScript, WebGL)
/server (TypeScript, Node.js)
/shared (schemas, types)
/tools (asset pipeline)

yaml
Copy code
- ESLint, Prettier, strict TS
- Unit tests
- CI: lint → test → build
- Version stamped with git hash

**Definition of Done**
- CI passes
- Client shows version + commit hash

---

### Task 1.2 — Web Client Shell
**Routes**
- `/` Title
- `/play` Game
- `/settings`

**Title Screen**
- Logo
- “Press Enter / A to Start”
- Settings button

**Settings**
- Screen shake toggle
- Master volume (0–100)
- Stored in `localStorage`

**Definition of Done**
- Navigation works
- Settings persist across reloads

---

### Task 1.3 — Rendering Baseline
**Specs**
- Virtual resolution: 1280×720
- Aspect-ratio preserved, letterboxed
- Render order:
  1. Background
  2. World
  3. VFX
  4. UI
- Debug overlay (F3): FPS, draw calls, textures, heap

**Definition of Done**
- Stable scaling on resize
- Debug overlay accurate

---

## Milestone 2 — Input, Movement, Camera

### Task 2.1 — Input System
**Actions**
- MoveX (-1..1)
- Jump
- Light
- Heavy
- Skill1–4
- Dodge
- Interact
- Pause

**Keyboard Defaults**
- A/D Move
- Space Jump
- J Light, K Heavy
- U/I/O/P Skills
- Shift Dodge
- E Interact
- Esc Pause

**Gamepad Defaults**
- Left stick Move
- A Jump
- X Light
- Y Heavy
- LB/RB Skill1/2
- D-pad Up/Down Skill3/4
- B Dodge
- Start Pause

**Definition of Done**
- Live input test screen
- Gamepad hot-plug works
- Rebind schema versioned

---

### Task 2.2 — Player Controller (2.5D)
**Movement Specs**
- Units: 1u = 1m
- Collider: 0.6w × 1.8h
- Max speed: 7.5 u/s
- Accel: 0.18s
- Decel: 0.12s

**Jump**
- Height: 3.2u
- Apex time: 0.55–0.65s
- Variable jump (-35% height on early release)
- Coyote: 100ms
- Buffer: 150ms

**Definition of Done**
- Movement test map
- Metrics within ±5% tolerance

---

### Task 2.3 — Camera
**Specs**
- Look-ahead: 2.5u
- Damp time: 0.12s
- Room-locked camera volumes
- Shake clamp: 8px

**Definition of Done**
- Multi-room demo
- No jitter or UI overlap

---

## Milestone 3 — Combat Framework

### Task 3.1 — Action Timeline System
**Features**
- State-based actions
- Timeline events:
  - HitboxStart / End
  - CancelStart / End
  - SpawnVFX
  - PlaySFX
- Shapes: rect + circle
- Millisecond precision
- Debug hitbox visualization

**Definition of Done**
- JSON-defined attack plays correctly
- Hitboxes align with visuals

---

### Task 3.2 — Core Combat
**Actions**
- Light combo (3 hits)
- Heavy attack
- Dodge

**Rules**
- Light damage: 10 / 12 / 15
- Heavy damage: 30
- Hitstop:
  - Light: 40ms
  - Heavy: 70ms
- Dodge:
  - Duration: 0.45s
  - Invuln: 120ms (starts at 80ms)

**Definition of Done**
- Dummy enemies take damage
- Cancel windows respected
- Knockdown triggers correctly

---

### Task 3.3 — Skills (4 Slots)
**System**
- Data-driven cooldowns
- Mana:
  - Max 100
  - Regen 8/s

**Placeholder Skills**
1. Dash strike
2. Projectile
3. AoE
4. Ultimate

**UI**
- Radial cooldown
- Numeric countdown (<3s)

**Definition of Done**
- Cooldowns & mana enforced
- UI accurate

---

## Milestone 4 — Levels & Dungeon Loop

### Task 4.1 — Level Format
**Supports**
- Terrain collision
- Enemy spawns
- Camera bounds
- Exit triggers
- Hazard zones

**Visuals**
- 3+ parallax background layers

**Definition of Done**
- One dungeon:
  - Start → 3 rooms → boss → exit

---

### Task 4.2 — Enemy AI
**Archetypes**
1. Melee
2. Ranged
3. Boss (3 phases)

**Rules**
- Telegraph ≥ 400ms
- Phase changes at 70% / 35% HP

**Definition of Done**
- Attacks readable and dodgeable
- Phase transitions consistent

---

### Task 4.3 — Results Screen
**Shows**
- Time
- Damage
- Deaths
- Grade (S/A/B/C)
- Loot list

**Definition of Done**
- Always displayed after dungeon
- Buttons functional

---

## Milestone 5 — UI Pages

### Task 5.1 — UI Framework
**Rules**
- 8px spacing grid
- 5% safe margin
- Base font: 16px @ 720p
- Anchors: all screen corners + center

**Definition of Done**
- UI scales consistently
- No clipping at any resolution

---

### Task 5.2 — Required Pages
- Title
- Character Select
- Hub
- Dungeon Select
- In-Game HUD
- Results
- Settings

**Definition of Done**
- All pages navigable
- Layouts match spec exactly

---

## Milestone 6 — Art & Asset Pipeline

### Task 6.1 — Art Bible
**Includes**
- Character proportions (anime)
- 3-tone shading rule
- Color palettes per element
- File naming conventions

**Definition of Done**
- Single authoritative art bible document

---

### Task 6.2 — Asset Pipeline
**Rules**
- Atlas max: 4096×4096
- Power-of-two textures only
- Audio: .ogg, normalized

**Definition of Done**
- CI fails on invalid assets
- Runtime loads atlases without stutter

---

### Task 6.3 — Vertical Slice Art
**Assets**
- 1 full hero
- 10 enemies
- 1 tileset + backgrounds

**Definition of Done**
- No placeholders visible in dungeon

---

## Milestone 7 — Online Co-Op

### Task 7.1 — Auth & Persistence
- Email/password or OAuth
- JWT access + refresh
- Tables: users, characters, inventory, progression

**Definition of Done**
- Session survives tab reload

---

### Task 7.2 — Real-Time Server
- WebSocket
- 20–30 Hz server tick
- Server authoritative combat
- Party matchmaking

**Definition of Done**
- 2–4 players complete dungeon together

---

### Task 7.3 — Prediction & Reconciliation
- Local prediction
- 100ms interpolation buffer
- Snap threshold: 1.2u

**Definition of Done**
- Playable at 150ms RTT without rubberbanding

---

## Milestone 8 — Economy & Live Ops

### Task 8.1 — Loot & Progression
- Data-driven drop tables
- Gear levels 1–10
- Deterministic early upgrades

**Definition of Done**
- Loot persists server-side

---

### Task 8.2 — Shop & Cosmetics
- Cosmetic-only items
- Preview before purchase
- Purchase audit log

**Definition of Done**
- Cosmetics persist and apply instantly

---

### Task 8.3 — Telemetry
**Events**
- Session start/end
- Dungeon start/end
- FPS samples
- RTT samples
- Error logs

**Definition of Done**
- Telemetry visible per build version

---

## Release Gate Checklist
- Browser matrix passed
- Performance budgets met
- No P0 bugs
- Multiplayer verified
- Asset pipeline deterministic

---

## Deliverables by Milestone
- M1: Bootable client
- M2: Movement + camera
- M3: Combat framework
- M4: Full dungeon loop
- M5: Complete UI
- M6: Art vertical slice
- M7: Multiplayer
- M8: Economy + telemetry