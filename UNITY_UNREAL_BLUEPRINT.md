# Open-World City Sandbox (GTA-Style) — Unity & Unreal Engine Blueprint

A production-oriented architecture blueprint for taking **Nightline City** from a browser prototype to a photorealistic open-world action/driving game in **Unreal Engine 5** or **Unity 6**.

---

## 1. Engine Selection

| Criterion | Unreal Engine 5 (Recommended for realism) | Unity 6 (Faster mobile/iOS iteration) |
| :--- | :--- | :--- |
| **Rendering** | Lumen GI + Nanite virtualized geometry (AAA cities out of the box) | URP (iOS 60 FPS) / HDRP (PC/Console) |
| **World Streaming** | **World Partition** + One File Per Actor (OFPA) | Addressables + Additive Scene Streaming |
| **Vehicles** | **Chaos Vehicles** plugin | WheelCollider / custom raycast suspension |
| **AI / Crowds** | **MassEntity / MassAI** + ZoneGraph | DOTS/ECS or NavMesh + Spatial Hash Grid |
| **iOS Target** | Higher minimum spec (iPhone 13+ recommended) | Very lightweight on older iPhones |

---

## 2. World Architecture & Streaming

Divide the city into a uniform grid of **256m × 256m streaming cells** across 3 LOD tiers:

```
CityWorld/
├── Persistent_Level (Time of day, audio mixer, HUD, player pawn)
├── Cells/
│   ├── Cell_X0_Y0 (HLOD distant skyline proxy + road spline + props)
│   ├── Cell_X1_Y0
│   └── ...
├── Districts/
│   ├── Downtown_Financial (High-rise Nanite/instanced glass towers)
│   ├── Central_Park (Foliage instancing, water plane, foot paths)
│   ├── Industrial_Harbor (Warehouses, container stacks, stunt ramps)
│   └── Residential_Hills (Mid-rise apartments, parking lots)
└── Shared/
    ├── RoadNetwork.json (Directed spline graph for traffic lanes)
    └── SidewalkGraph.json (Pedestrian waypoints + crosswalk links)
```

### Key Optimization Rules
- **Hierarchical Instanced Static Meshes (HISM / GPU Instancing)** for streetlights, traffic cones, trees, windows, and modular building facades.
- **Texture Atlases + Trim Sheets** for buildings instead of unique 4K textures per tower.
- **Baked / Hybrid Reflections** (planar or probe captures on wet asphalt puddles).
- **Object Pooling** for traffic cars, pedestrians, projectiles, shell casings, particles, and decals (tire skids).

---

## 3. Core Gameplay Systems

### A. Seamless On-Foot ↔ Vehicle State Machine
```
[OnFootState] ──(Interact within 2.5m of door)──► [EnteringVehicle]
     ▲                                                    │
     └──────────(Exit: raycast safe side)────────── [DrivingState]
```
- Reparent character mesh & switch active Input Mapping Context (**OnFoot** vs **Driving**).
- Smooth camera rig blend (0.35s SpringArm interp) between over-the-shoulder aim and speed-scaled chase cam.
- Disable character capsule collision while seated; re-enable with overlap check on exit so the player never spawns inside a wall.

### B. Arcade-Sim Vehicle Physics (Raycast Suspension)
Use 4 wheel raycasts per car for predictable drifting without WheelCollider flip bugs:
1. **Suspension**: Hooke's law spring + velocity damper (`F = k * compression - c * v_rel`).
2. **Forward Drive**: Torque curve sampled by normalized RPM × gear ratio.
3. **Lateral Grip (Drift)**: Compute lateral wheel slip speed; apply counter-force clamped by tire grip curve (`normalGrip` vs `handbrakeDriftGrip`).
4. **Anti-Roll Bar**: Apply opposite vertical impulse across left/right wheels to prevent rolling during sharp high-speed turns.
5. **Damage Zones**: Velocity-weighted collision callbacks drive hood smoke → engine fire → explosion pool.

### C. Traffic, Pedestrian & Police AI
- **Road Graph (`ZoneGraph` / custom spline graph)**: Each lane segment stores direction, speed limit, turn connectors, and traffic-light state.
- **Tiered Simulation Bubble**:
  - **0–80m**: Full physics, animated suspension, brake lights, horn, evasive raycasts.
  - **80–250m**: Simplified kinematic follow along spline; zero expensive suspension casts.
  - **250m+**: Despawn back into pool.
- **Wanted System (0–5 Stars)**:
  - `Heat` score (0–500) raised by witnessed crimes (hijacking, ramming, gunfire).
  - **1★**: Patrol cruiser pursuit.
  - **2★**: Interceptors + PIT maneuvers + gunfire.
  - **3★**: Roadblocks across major intersections.
  - **4★**: Heavy armored SWAT vans + helicopter spotlight.
  - **5★**: Citywide lockdown + relentless pursuit.
  - **Evade Timer**: Starts only when no active officer holds line-of-sight (raycast from cop roof to player vehicle). Entering a **Repair/Respray Garage** clears heat immediately.

### D. Missions & Contracts Framework
Data-driven `ContractDefinition` (ScriptableObject / DataAsset):
- `Id`, `Title`, `PickupWaypoint`, `DropoffWaypoint`, `TimeLimitSec`, `RewardCash`, `MinHeatOnPickup`, `SpawnEscortCount`.
- Decouple objective triggers via an event bus (`OnEnteredZone`, `OnPackageCollected`, `OnDelivered`, `OnWantedChanged`).

---

## 4. Audio Architecture (Wwise / FMOD / MetaSounds)
- **Vehicle Engine**: Granular RPM loop crossfaded across idle / mid / high load layers driven by normalized RPM + throttle.
- **Tire Screech**: Filtered noise + pitch modulation driven by lateral slip ratio.
- **Spatial Sirens**: 3D attenuated Doppler-enabled loops (switch to interior low-pass when inside a closed car).
- **City Ambience**: Bed layer blending wind, distant traffic hum, and rain intensity on asphalt/rooftop surfaces.

---

## 5. Recommended Folder Layout (Unity 6)

```
Assets/_Nightline/
├── Art/ (Buildings/, Vehicles/, Characters/, VFX/, Textures/)
├── Audio/ (Engine/, Sirens/, Ambience/, SFX/)
├── Data/ (VehicleSpecs/, Contracts/, WeatherPresets/)
├── Prefabs/ (Vehicles/, Props/, UI/)
├── Scenes/ (Bootstrap.unity, City_Persistent.unity, Cells/)
└── Scripts/
    ├── Core/ (GameState.cs, ObjectPool.cs, EventBus.cs)
    ├── Player/ (OnFootController.cs, CameraRig.cs, WeaponSystem.cs)
    ├── Vehicles/ (ArcadeCarPhysics.cs, VehicleInteractable.cs, VehicleSpec.cs)
    ├── AI/ (TrafficAgent.cs, RoadGraph.cs, PedestrianAI.cs, PoliceDirector.cs)
    ├── Systems/ (WantedSystem.cs, MissionDirector.cs, WeatherController.cs)
    └── UI/ (MinimapRenderer.cs, HudController.cs, TouchControls.cs)
```

---

## 6. iOS / Mobile Performance Targets
- **Frame Budget**: 16.6 ms (60 FPS) or 33.3 ms (30 FPS battery mode).
- **Draw Calls**: < 180 on iPhone via instancing + static batching.
- **Triangles Visible**: < 350k–600k on mobile URP.
- **Resolution Scale**: Dynamic resolution (0.75×–1.0×) keeping UI sharp at native DPR.
- **Controls**: Floating left steering joystick / buttons + right gas/brake/drift/fire + auto-aim assist option when on foot.

---

## 7. Next Build Milestones
1. **Milestone 1 (1–2 weeks)**: Single city block, raycast sports car, camera rig, touch controls.
2. **Milestone 2 (2–3 weeks)**: World streaming (4×4 grid), road graph traffic, day/night/rain lighting.
3. **Milestone 3 (2–3 weeks)**: On-foot ↔ vehicle entry, weapons, police chase + wanted stars, repair garages.
4. **Milestone 4 (2–4 weeks)**: Contracts, audio layers, optimization pass, TestFlight iOS build.
