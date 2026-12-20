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

Vehicle meshes are generated from custom tapered body sections, swept wing surfaces, canopies, engines, landing gear, helicopter rotor assemblies, shaped ship hulls, bridge structures, track or wheel assemblies and other fittings. This is an evolving procedural-model system, not a set of professionally authored DCS-quality asset packs.

## Cockpits and vehicle systems

The first cockpit systems pass adds an interior dashboard, animated digital flight/system displays, heading, simulated airspeed, altitude, vertical-speed, throttle, fuel, engine condition, gear and high-lift-surface status. Cockpit/chase camera views are available.

The simplified handling models differ by platform domain:

- **Aircraft:** throttle, speed response, lift, drag, pitch, roll, yaw, vertical speed, fuel use and a simplified low-speed/stall warning.
- **Helicopters:** collective lift, cyclic attitude, rotor animation and altitude limits.
- **Ships:** acceleration inertia, rudder/heading response and wave motion.
- **Submarine:** three-dimensional depth changes and course control.
- **Ground vehicles:** steering, acceleration and terrain-following movement.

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

Friendly aircraft/rotary escorts, naval support vessels, ground support vehicles and crew use formation-following behaviours. Survey drones patrol around mission sectors. Mission completion saves local campaign experience, completed mission count, rank and best score in browser storage.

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
- **G:** Landing gear.
- **B:** High-lift surfaces.
- **V:** Cockpit / external chase view.
- **Left click:** Non-lethal sensor tag against training drones.
- **Escape:** Pause / resume.

## Technical notes

- One standalone HTML file; no build step or API key.
- Three.js r128 is loaded from a CDN.
- Campaign records use browser localStorage.
- JSON export/import is not implemented yet.
- The game source passes a JavaScript syntax check; live browser gameplay and visual QA remain necessary.
