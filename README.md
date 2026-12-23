# Minor Light
v0.4.14

![Minor Light title screen, with a moth circling a candle above the campaign menu](screenshots/title-screen.png)

A digital adaptation of an original physical tabletop roguelike, playable on desktop and mobile browsers.

**[Available for playtesting](https://wkriigel.github.io/ml/)**

Navigate a maze of your own making by creating pathways, gathering items, and learning new abilities while trying to survive the perils of night.

- 211 custom dice (72 distinct): containing pathway layouts, items, and abilities.
- 41 collectible action cards with abilities that bend the rules in your favor.
- 8 power item types. Find candles, bells, campfires, censers, dreams, moths, memories, and waypoints to aid in your survival.
- 29 levels across a connected world of 6 tiers with ever-deepening challenges.
- 7 character classes.

This package also includes a custom game design toolkit for building and maintaining game components, visual styles, copy, maps, and levels without writing code.

## Screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="screenshots/gameplay.png" width="420" alt="Night play with connected pathway dice and the Lie card selecting a target"> | <img src="screenshots/mobile.png" width="260" alt="Portrait mobile layout with the board, dice hand, resources and touch controls"> |
| *Connected pathway dice and action cards.* | *Mobile portrait layout* |

<img src="screenshots/dice.png" width="420" alt="Objective and pathway dice in their trays">

*Custom pathway and objective dice.*

<img src="screenshots/cards.png" width="820" alt="Card supply showing green, purple, red and orange action cards">

*Action cards, abilities, and color families.*

## Game design toolkit

<img src="screenshots/authoring-tool.png" width="820" alt="Asset builder with a connected world map, level setup, dice palette and nine-cell face editor">

*Asset builder: world map, level configuration, and dice construction.*

<img src="screenshots/studio-colors.png" width="360" alt="Studio palette ramps for cards, dice, artwork and controls">

*Studio: palette ramps for cards, dice, artwork, and controls.*

## Stack

The project contains a bespoke system of documentation, design standards, roadmaps, and tickets. Development is tracked in Linear and split across multiple engineer agents, with automated tests and repeatable gameplay scenarios.

**Game:** JavaScript, HTML, CSS, Canvas.

**Authoring tools:** TypeScript, React, React Flow, Vite.

**Testing:** Node.js, browser automation.

**Model:**

```
Minor Light
├── World
│   ├── Tiers
│   ├── Map cards
│   │   ├── Levels
│   │   └── Seated dice
│   ├── Routes between maps
│   └── Charm
├── Player
│   ├── Runs and attempts
│   ├── Destinies (classes)
│   ├── Hand and bag
│   └── Inventory
├── Game components
│   ├── Dice
│   │   ├── Faces
│   │   ├── Cells
│   │   └── Glyphs
│   ├── Cards
│   │   ├── Action cards
│   │   └── Rule cards
│   ├── Chips
│   │   ├── Memories
│   │   ├── Waypoints
│   │   └── Bells, campfires, censers
│   └── Items
│       ├── Candles
│       └── Moths
├── Game systems
│   ├── Placement and pathways
│   ├── Glyph effects
│   ├── Piece locations
│   ├── Day and night
│   ├── World travel
│   ├── Progression
│   └── Saves
├── Presentation
│   ├── Shared renderers
│   ├── Bitmap glyph font
│   ├── Visual system
│   ├── Motion
│   ├── Desktop
│   └── Mobile
├── Authoring
│   ├── Asset builder
│   │   ├── World editor
│   │   ├── Level editor
│   │   └── Dice editor
│   ├── Studio
│   └── Card Lab
└── Verification
    ├── Rules tests
    ├── Interface tests
    └── Browser workflows
```

## Release versions

- **0.4**: one continuous world with a travel map, memories and waypoints that carry over between runs, randomized loot, save slots, and an in-game guide.
- **0.3**: mobile support, action cards, classes, inventory, and die authoring.
- **0.2**: world map, items with markers, and map authoring tool.
- **0.1**: initial duplication of physical game.
