# FRONTLINE — Combined-Platform Simulation

A single-player browser vehicle and aviation simulation in the **PEACE & WAR** repository.

## Play

Open [the game page](./index.html). Three.js r128 is loaded from a CDN, so an internet connection is needed when the game starts. Enable GitHub Pages for the repository to publish the site.

## Hangar

The hangar currently contains **43 fictional platform variants**:

- **Fixed-wing aircraft:** multirole fighter, interceptor, bomber, transport, advanced trainer, tactical support, maritime patrol, aerial refueller, airborne command aircraft and three UAV/survey types.
- **Rotary wing:** utility, scout, heavy-lift, search-and-rescue and tilt-rotor platforms.
- **Naval:** frigate, destroyer, cruiser, aircraft carrier, amphibious ship, fleet support ship, corvette, patrol craft, research vessel, replenishment ship and icebreaker.
- **Subsea:** deep-ocean submarine.
- **Ground:** tracked support vehicle, armoured carrier, reconnaissance vehicle, infantry mobility vehicle, engineering carrier, logistics truck, bridge engineer, mobile sensor, recovery vehicle, medical vehicle, scout utility vehicle, air-safety support vehicle and command post.

Vehicle meshes now include additional generated subassemblies: framed cockpit glazing, cabin windows and door seams, engine inlet fans and hubs, landing-gear hubs and brake details, control-surface fairings, helicopter cabin glazing and rotor-head fittings, ship portholes/boats/masts/deck lights, submarine hydroplanes and ground-vehicle hatches, grilles, mirrors, wheel hubs and track pads. These are hand-authored procedural geometry additions, not imported artist-built or scanned DCS-quality asset packs.

## Cockpits and vehicle systems

The cockpit console now has 28 clickable controls and display selectors across PFD, navigation, engine, systems, fuel and checklist pages. Controls include autopilot, heading and altitude/speed/depth hold, NAV tracking, heading/altitude selectors, gear/anchor/ballast, flaps/stabilizer/traction modes, engine start/shutdown, battery, hydraulic and fuel pumps, anti-ice, lights, rotor governor, parking brake, trim, communications and system checks. Buttons change simulation state and update the instrument displays; they are not decorative.

The refreshed simplified handling models differ by platform domain:

- **Aircraft:** throttle/engine response, speed-energy relationship, lift/drag, angle-of-attack approximation, coordinated pitch/roll/yaw, trim, gear/flap drag, fuel use and low-speed/stall indication.
- **Helicopters:** collective, cyclic attitude, rotor RPM/governor, rotor inertia approximation, translational-lift and ground-effect approximations, and altitude hold.
- **Ships:** acceleration inertia, heading hold/NAV steering, anchor control and wave motion.
- **Submarine:** depth control, depth hold, ballast state and course navigation.
- **Ground vehicles:** steering, throttle, speed hold, parking brake, traction mode and terrain-following movement.

These are original game-simulation models, not certified flight dynamics, real aircraft procedures or full naval hydrodynamics.

## Theatres and missions

Five generated theatres are available:

1. North Reach — coastal terrain and an airfield/port environment.
2. Grey Peak — alpine ridges and valleys.
3. Red Basin — arid basin and mesa terrain.
4. White Meridian — arctic terrain and coastline.
5. Pelagic Chain — island and open-ocean environment.

The terrain pass adds a larger heightfield, vertex-coloured ground, fog, coastlines, hills, rocks, trees, roads, runway markings, hangars and port structures. Mission profiles include patrol, reconnaissance, convoy escort, search and rescue, carrier operations, ground mobility, fleet navigation and training-drone exercises.

## Carrier operations

Carrier missions can generate a moving-looking flight-deck environment with deck markings, island/superstructure, bridge glazing, mast equipment and parked aircraft. The selected aircraft can begin from the carrier-area start point and complete the mission checkpoints. This is an early deck-operation exercise, not a full carrier launch/recovery procedure or DCS-grade deck crew simulation.

## Friendly AI and progression

Friendly aircraft, rotary-wing craft, ships, ground vehicles and crew now receive mission-dependent roles. Depending on the selected exercise, units transit to assigned sectors, orbit or hold on station, form lead/trail escort positions, support rescue scenarios, patrol separate survey sectors, and emit status/report messages. Their behaviour is still lightweight browser-game AI, not a full multi-agent planning or DCS-grade simulation system. Survey drones continue to patrol training sectors. Mission completion saves local campaign experience, completed mission count, rank and best score in browser storage.

## Customisation

Select a platform, theatre, mission, livery and support equipment. The support catalogue currently includes mapping, rescue, communications, endurance, training evaluation, cargo/logistics, weather sampling, optical observation, medical support and maritime survey modules.

## Safety and scope

This is a fictional, non-graphic game. There are no functional missiles, rockets, bombs, guns or cannons, no real-world targeting systems and no operational weapon instructions. The custom equipment modules are visual/support loadouts; opposing contacts are autonomous exercise drones handled through a non-lethal sensor-tag mechanic.

## Controls

- **W / S:** Aircraft pitch; surface-vehicle throttle.
- **A / D:** Aircraft roll; surface steering.
- **Q / E:** Yaw or rudder.
- **Shift / Ctrl:** Throttle.
- **R / F:** Helicopter collective or submarine depth.
- **G / B:** Landing gear or surface brake / high-lift or auxiliary mode.
- **Cockpit buttons:** Use the clickable avionics panel for autopilot, heading/NAV, altitude/depth/speed holds, engine, electrical, hydraulic, fuel, lights, trim and checklist functions.
- **V:** Cockpit / external chase view.
- **Click the game view:** Enable mouse-look / pointer-lock.
- **F2:** Release pointer-lock without pausing in cockpit view so you can use the clickable avionics panel.
- **Left click while mouse-look is locked:** Non-lethal sensor tag against training drones.
- **Escape:** Pause / resume.

## Technical notes

- One standalone HTML file; no build step or API key.
- Three.js r128 is loaded from a CDN.
- Campaign records use browser localStorage.
- JSON export/import is not implemented yet.
- The game source passes a JavaScript syntax check; live browser gameplay and visual QA remain necessary.
