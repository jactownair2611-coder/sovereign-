# PEACE & WAR

**A World of Nations — single-player grand strategy and country simulator**

Peace & War is a fresh standalone browser game. Open `index.html` to play, or enable GitHub Pages for the repository to publish it as a website.

## First playable systems

- 96 fictional countries across six continents, with generated national profiles and a selectable political map.
- Country statistics covering population, GDP, treasury, stability, healthcare, diplomacy, education, social development, technology, resources and national forces.
- Pause, slow and faster simulation speeds, with a deliberate day-by-day calendar.
- Government reform, tax and public-service budgets, criminal-justice policy and public stability.
- Diplomacy, leader summits, non-aggression agreements, alliances, overseas access agreements and trade.
- Long-term city, road, school, hospital, airport, port, library, police and research construction.
- Cabinet appointments, official salaries, experience and promotions.
- Open-ended research fields for civilian, medical, industrial, defence, energy and space science.
- Named national equipment/platform programmes with abstract attributes and production queues.
- Strategic readiness, overseas stationing, deterrence policy and high-level conflict simulation.
- Domestic unrest, revolutionary crises, disease outbreaks, medical research and alliance health cooperation.
- AI countries that develop infrastructure, choose research priorities and make diplomatic decisions.
- Browser autosaves, manual saves, and JSON export/import.

## Saving

Use **SAVE** in the game to save in the current browser. Use **JSON** to export a portable campaign file. The lobby's **IMPORT SAVE** button restores an exported campaign. Browser saves remain on that browser and device; export a JSON copy to move a campaign elsewhere.

## Run locally

Open `index.html` in a modern desktop browser. The game has no build step and does not require an API key or online multiplayer service.

## Design notes

The map is a stylised fictional political map with procedural country boundaries. Military equipment and conflict are represented through abstract strategy-game statistics rather than real-world construction or tactical instructions. The simulation is designed as an expandable foundation; not every planned system is fully implemented yet.

## Additional project: FRONTLINE

A separate combined-platform simulation is available in [`frontline-training/`](./frontline-training/). Its 43 fictional platforms span aircraft, helicopters, drones, ships, submarines and ground vehicles. The latest milestone adds detailed procedural subassemblies, a 28-control clickable cockpit avionics panel, updated aircraft and rotor handling, domain-aware autopilot/system controls, and mission-role friendly AI for patrol, escort, reconnaissance and rescue exercises. Five generated theatres, carrier-deck scenery, support-equipment customisation and local campaign progression remain available. Weapon systems are omitted; the game uses a non-lethal training-tag system. Open [FRONTLINE](./frontline-training/index.html) and read [its instructions](./frontline-training/README.md).
