# FRONTLINE — Combined-Platform Simulation

A standalone, single-player browser simulation in the **PEACE & WAR** repository.

## Play

Open [the game page](./index.html). The simulation loads Three.js from a CDN, so an internet connection is required when you launch it. When the repository is published with GitHub Pages, its URL will be:

`https://<your-github-pages-domain>/<repository>/frontline-training/`

## Selectable platforms

The hangar contains fictional, custom-built procedural 3D platforms:

- **Fixed-wing:** Vesper F-9 multirole fighter, Rook interceptor, Aster bomber, Atlas transport and Lynx reconnaissance UAV.
- **Rotary-wing:** Kestrel utility helicopter and Mako scout helicopter.
- **Naval:** Sentinel frigate, Crown destroyer, Resolute cruiser, Meridian aircraft carrier and Abyss submarine.
- **Ground:** Mammoth tracked support vehicle, Badger armoured carrier and Scout reconnaissance vehicle.

Aircraft use tapered lofted fuselages, swept wing surfaces, tail surfaces, canopies, engine nacelles, landing gear and independent high-lift surfaces. Helicopters have a fuselage, tail boom, rotor assembly and landing skids. Ships have shaped hulls, decks, superstructures, bridge windows and masts. Ground platforms have hull sections, glazing, road-wheel or track assemblies and sensor fittings. These are procedural game models, not imported, artist-authored DCS-quality asset packs.

## Theatres and missions

Five generated environments are available: North Reach coastal theatre, Grey Peak alpine valley, Red Basin desert range, White Meridian arctic coast and Pelagic Chain open ocean.

Mission profiles include patrol, long-range reconnaissance, friendly convoy escort, search and rescue, carrier operations, ground mobility, fleet navigation and contested training-drone exercises. Three dynamic checkpoints, friendly support units, autonomous exercise drones, a minimap, mission timer and scoring are included.

## Controls

- **W / S:** Aircraft pitch; surface-vehicle throttle.
- **A / D:** Aircraft roll; surface steering.
- **Q / E:** Yaw or rudder.
- **Shift / Ctrl:** Aircraft throttle.
- **R / F:** Helicopter collective or submarine depth.
- **G:** Landing gear.
- **B:** High-lift surfaces.
- **V:** Cockpit / external chase camera.
- **Left click:** Non-lethal sensor tag against training drones.
- **Escape:** Pause and resume.

The handling is an original simplified game simulation. It is not a real aircraft flight model, naval hydrodynamics model or training reference.

## Customisation and progression

Choose a vehicle, theatre, mission, support package and livery before deployment. Support packages affect simulated endurance, friendly coordination and mission scoring. Successful missions award local campaign experience and rank progression. Best score, completed missions and campaign experience are saved in the current browser.

## Scope

This is a fictional, non-graphic simulation. Opposing units are autonomous training drones; target interaction uses a non-lethal sensor-tag mechanic. Equipment customisation is limited to mapping, rescue, communications, range, cargo and training-support packages. Real-world weapon specifications, weapon construction, targeting procedures and tactical attack instruction are not part of the game.

## Technical notes

- One standalone HTML file; no build step or API key.
- Three.js r128 is loaded from a CDN.
- Campaign records use browser localStorage.
- JSON export/import is not yet implemented in this version.
