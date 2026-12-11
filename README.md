# Minor Light
v0.4.1

![Minor Light title screen](docs/screenshots/title-screen.png)

A digital adaptation of an original physical tabletop roguelike, playable on desktop and mobile browsers.

**[Available for playtesting](https://wkriigel.github.io/ml/)** 

Navigate a maze of your own making by creating pathways, gathering items, and learning new abilities while trying to survive the perils of night.

- 50 custom dice containing pathway layouts, items, and abilities.
- 30 collectible action cards with abilities that bend the rules in your favor.
- 8 power item types. Find candles, bells, campfires, dreams, moths, memories, and waypoint keys to aid in your survival.
- 25 levels across a connected, multi-tiered world with ever-deepening challenges.
- 6 character classes to unlock.
- 5 possible endings.

This package also includes a custom game design toolkit for building and maintaining game components, visual styles, copy, maps, and levels without writing code.

| Desktop | Mobile |
| --- | --- |
| ![Desktop gameplay](docs/screenshots/gameplay.png) | <img src="docs/screenshots/mobile.png" width="320" alt="Mobile gameplay"> |

*Custom pathway and objective dice.*

![Dice collection](docs/screenshots/dice.png)

*Action cards, abilities, and color families.*

![Card collection](docs/screenshots/cards.png)

*Game design toolkit: world map, level configuration, and dice construction.*

![Asset builder](docs/screenshots/authoring-tool.png)

## Stack

The project contains a bespoke system of documentation, design standards, roadmaps, and tickets. Development is tracked in Linear and split across multiple AI agents, with automated tests and repeatable gameplay scenarios.

[Architecture](docs/current/ARCHITECTURE.md) · [Tooling](tools/README.md) · [Asset builder](tools/asset-builder/README.md) · [Play guide](docs/PLAYTESTING.md)

**Game:** JavaScript, HTML, CSS, Canvas.

**Authoring tools:** TypeScript, React, React Flow, Vite.

**Testing:** Node.js, browser automation.

**Model:**

Minor Light
├── World
│   ├── Campaign
│   ├── Gates
│   ├── Maps
│   └── Levels
├── Player
│   ├── Classes
│   ├── Abilities
│   ├── Resources
│   └── Inventory
├── Game components
│   ├── Dice
│   │   ├── Faces
│   │   ├── Cells
│   │   └── Glyphs
│   ├── Cards
│   │   ├── Effects
│   │   ├── Costs
│   │   └── Duration
│   ├── Charms
│   └── Items
├── Game systems
│   ├── Pathways
│   ├── Placement
│   ├── Effect resolution
│   ├── Progression
│   └── Persistence
├── Presentation
│   ├── Shared renderers
│   ├── Visual system
│   ├── Desktop
│   └── Mobile
└── Authoring
    ├── World editor
    ├── Level editor
    ├── Dice editor
    ├── Studio
    └── Card Lab

**Release Versions:**
* 4.0 (in progress) loot randomization, waypoints, metaprogression
* 3.0 mobile support, action cards, classes
* 2.0 world map
* 1.0 initial duplication of physical game
