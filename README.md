# Rule-Based Floor Plan Generator

A layout engine that turns a list of rooms into a single-storey floor plan, using geometry and rules instead of a machine learning model. Give it room counts (for example 3 bedrooms and 2 bathrooms) and it places the rooms, checks the result and draws it as an SVG with walls, doors, labels and dimensions.

Room sizes and proportions are not guesses: they come from statistics of [ResPlan](https://www.kaggle.com/datasets/resplan/resplan), a dataset of 17,000 residential floor plans.

![Generated plan: 3 bedrooms, 2 bathrooms, kitchen, storage and balcony](server/src/render/sample_output.svg)

## Status

| Part | State |
| --- | --- |
| Rule engine: room list, placement, solver, validation | Working, tested |
| SVG drawing: walls, doors, labels, dimensions | Working |
| Dataset statistics (Python) | Done, results are in the repository |
| Express server | Health check only; no plan routes yet |
| MongoDB | Plan schema written, not used yet |
| React client | Starter page only |
| DXF export, 3D view, cost estimate | Not started |

For a complete web application built around the same problem, with a trained model, an editor, 3D view and DXF export, see [AI_Floor_Planner](https://github.com/mohdalii/AI_Floor_Planner).

## Try it

You need Node.js 20.19 or newer. The engine and the drawing code use only Node's built-in modules, so there is nothing to install.

```bash
git clone https://github.com/mohdalii/Floor-planner-project.git
cd Floor-planner-project

node server/src/ruleEngine/demo.js     # generate one plan and print every check
node server/src/render/demo.js         # draw it: server/src/render/sample_output.svg
```

## How it works

```mermaid
flowchart LR
    R["ResPlan statistics<br/>(Python)"] --> C["constants.js<br/>sizes, proportions"]
    I["Room counts"] --> P["buildRoomProgram"]
    C --> S
    P --> M["buildAttachMap<br/>which room opens off which"]
    M --> S["seedLayout<br/>first placement"]
    S --> L["solveLayout<br/>fix conflicts"]
    L --> V["validateLayout<br/>9 checks"]
    V --> W["buildWallNetwork<br/>placeDoors"]
    W --> O["SVG drawing"]
```

1. **Dataset statistics.** `data-analysis/seed_stats.py` reads the ResPlan plans and works out typical room shares and proportions, such as a bedroom taking about 15% of the area. The results are saved in `rule-constants.seed.json`, which the engine loads.
2. **Room programme.** Room counts become a list of rooms. A hallway and a front door are always added.
3. **Attachment map.** Decides which room each room opens from: bedrooms off the hallway, kitchen off the living room, storage off the kitchen, and a bathroom attached to each bedroom when there are enough of them.
4. **Seeding.** Places the living room at the front, the hallway behind it, the bedrooms in a row behind that, and the other rooms along the wall of the room they belong to.
5. **Solver.** Looks for rooms that still break a rule and tries small moves. It compares options in order: less overlap first, then better room relationships, then staying close to the starting position.
6. **Validation.** Nine checks, including no overlaps, front door on an outside wall, kitchen next to the living room, and a breadth-first search proving that every room can be reached from the living room.
7. **Drawing.** Room edges that nearly line up are merged into shared walls, a door opening is cut between each pair of connected rooms, and the plan is written as SVG.

## Tests

```bash
cd server
npm test
```

The test generates 672 plans, covering every combination of 1-6 bedrooms, 0-6 bathrooms, 0-1 kitchens, 0-3 balconies and 0 or 2 storage rooms, and runs all nine checks on each:

```
overall pass rate: 672/672 (100.0%)
```

## Tech stack

| Technology | Used for |
| --- | --- |
| JavaScript (Node.js, ES modules) | Rule engine, geometry and SVG drawing |
| `node:test` | Batch test |
| Python (standard library) | Dataset statistics |
| Express, Mongoose, React, Vite | Set up for the web application, not connected yet |

## Project structure

```
data-analysis/          Python scripts and the statistics they produced
server/src/ruleEngine/  room list, attachment map, seeding, solver, validation, tests
server/src/render/      walls, doors and SVG drawing
server/src/             Express app, database connection, Plan schema
client/                 React starter
```

## Limitations

- The outline is always a rectangle, so plans can contain unused space between rooms.
- With two or more balconies, the front door can be drawn away from the living room.
- Inputs outside the tested ranges are not limited yet, and may produce plans that fail a check.
- Windows, staircases and building-code rules are not modelled. The plans are concept sketches.

## Credits

Room statistics come from **ResPlan**, a dataset of 17,000 residential floor plans on [Kaggle](https://www.kaggle.com/datasets/resplan/resplan), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for non-commercial use.

## Author

**Mohammed Ali**: [Portfolio](https://mohdali.vercel.app/) · [GitHub](https://github.com/mohdalii)
