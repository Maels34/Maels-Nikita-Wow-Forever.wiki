🇫🇷 [Version française](Map-Ruler-FR)

# Map Ruler

Measure distances on the world map like Google Maps: between two points, or along a path of as many points as you want.

<!-- IMAGE: ![A path measured across a zone, with the panel](images/map-ruler/path.png) -->

## Measuring

1. Open the world map and turn measuring on: the round **ruler button** on the map (under GatherMate Forever's), the OpenMap menu, `/ruler`, or a key binding.
2. **Left-click** the map to add a point, **right-click** to remove the last one.
3. **Finish** when you're done: the next click on the map starts a new measure. Click a finished measure (or its tab) to resume it.

Points stay where you put them when you change zone or zoom, and a path can cross several zones.

## The panel

The movable panel shows, for the selected measure:

- **Points** and **total distance**, **last leg**;
- **to cursor**: the distance from the last point to your mouse, before you click;
- **you to last point**: how far you are from it;
- **loop**: close the path to get its **perimeter** and **area**;
- **travel times** on foot, with a 60% mount and a 100% mount.

Buttons: Measure (on/off), Undo, Loop, Clear, New measure, Finish / Resume.

<!-- IMAGE: ![The panel: distances, loop and travel times](images/map-ruler/panel.png) -->

## Several measures

Keep up to **6 measures** at once, each with its own colour and tab in the panel. Click a point of another measure, or its tab, to edit it; right-click a tab to delete that measure. The panel also compares the selected measure with the others.

<!-- IMAGE: ![Three measures in different colours with their tabs](images/map-ruler/measures.png) -->

## Ruler button

- **Left-click**: measuring on/off
- **Right-click**: clear the selected measure

## Commands

| Command | Effect |
|---|---|
| `/ruler` (or `/regle`, `/mesure`) | Measuring on/off |
| `/ruler clear` | Clear the selected measure |
| `/ruler undo` | Remove the last point |
| `/ruler loop` | Close / open the loop |
| `/ruler new` | Start a new measure |
| `/ruler 2` | Select measure 2 (1 to 6) |

## Key bindings

Options → Key Bindings → AddOns → Map Ruler: measuring on/off, clear the selected measure, next measure, finish / resume the measure.
