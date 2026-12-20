🇫🇷 [Version française](Which-Addon-FR)

# Which Addon?

Hover any part of the interface to see which addon it belongs to. Handy to find out what is drawing a frame, a button or a tooltip line, or to track down a conflict between addons.

<!-- IMAGE: ![Inspect mode: the box next to the cursor and the outlined frame](images/which-addon/inspect.png) -->

## Inspect mode

Turn it on with `/quel` (or `/whichaddon`), the minimap button, the addon compartment, or a key binding. Then move the mouse over the interface:

- the hovered frame is **outlined**;
- a box next to the cursor shows the **addon** that owns it (Blizzard's own UI is named as such), the frame's name, the **clue** used to find it, and its parents;
- when an addon changed a Blizzard frame, the box adds **Modified by** that addon.

| Key | Effect |
|---|---|
| **Shift** | Print the result to the chat (to copy or share it) |
| **Ctrl** | Freeze the tooltip on screen, then hover each of its lines to see which addon added it. Ctrl again releases it |
| **Escape** | Quit inspect mode |

<!-- IMAGE: ![A frozen tooltip: hovering a line shows the addon that added it](images/which-addon/frozen-tooltip.png) -->

## How it finds the addon

From the strongest clue to the weakest, going up the frame's parents until one answers:

1. the frame's **global name** (the game knows which addon created it);
2. the **source file** it was created in;
3. the **frame's fields** (set by the addon that built it);
4. as a last resort, a frame name **starting with an addon's name** (shown as guessed).

Frames the game protects from addons are shown as protected.

## Minimap button

Click to toggle inspect mode, drag to move it. `/quel button` hides or shows it.

## Commands

| Command | Effect |
|---|---|
| `/quel` or `/whichaddon` | Inspect mode on/off |
| `/quel button` | Show / hide the minimap button |

Key binding: Options → Key Bindings → AddOns → Which Addon?. Also works on retail (12.1).
