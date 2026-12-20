🇫🇷 [Version française](Craft-Bench-FR)

# Craft Bench

Plan your crafts: what they cost in materials, what you still have to buy once your stock is deducted, whether to buy or craft the intermediate reagents, and what you earn selling the result.

![The bench with a few recipes](images/craft-bench/bench.jpg)

## Requirements

- **[My forever recipe book](https://www.curseforge.com/wow/addons/my-forever-recipe-book)** (required): the recipes of every profession.
- **[Auctionator](https://www.curseforge.com/wow/addons/auctionator)** (optional): auction house and vendor prices. Without it, type prices by hand.
- **OneForAll** (optional): skill-up plan and guild recipes, see [below](#with-oneforall).

## Opening it

- `/craftbench` or `/etabli`
- The minimap button (left-click), or a key binding (Options → Key Bindings → AddOns)
- The **Craft Bench** tab on any profession window

## The bench

Search any recipe in English or French, set the quantity and add it to the crafting list. Show one list for all professions, or only the chosen profession.

Each recipe gets a card:

- **Cost**: per unit, what is **left to buy** with your stock deducted, and the total without stock.
- **Resale**: AH value after the 5% cut, and the **profit**.
- **Status at a glance**: a coloured strip tells whether this character can craft it now (green, with how many), knows it but lacks materials (yellow), or doesn't know it or lacks the skill (red, with the alt who knows it).
- **Craft ×N** crafts it while the profession window is open. Each craft counts the recipe down; it leaves the list once all are made.
- **Where to learn it**: hover the recipe's name to see the trainers of your faction (zone, coordinates, fee), vendors, drops, quests… and a pattern's AH price.

![A card: status strip, cost, resale and profit](images/craft-bench/card.jpg)

![Tooltip on a recipe name: where to learn it](images/craft-bench/recipe-tooltip.jpg)

## Shopping list and buy vs craft

The shopping list is a tree: crafted reagents (bolts of cloth…) show their own materials underneath, with **buy vs craft** per unit and what the cheaper option saves.

- Crafting is only offered for professions your characters have; you can force buy or craft on any reagent.
- **Auctionator list** creates the matching Auctionator shopping list in one click.
- **Clear the list** empties the bench (with a confirmation).

![Shopping list as a tree with buy vs craft](images/craft-bench/shopping-list.jpg)

![The shopping list on the right of the bench](images/craft-bench/bench.jpg)

## Stock

Craft Bench reads the bags of every character at login and the bank each time you open it. A stock like `36 (30)` means 36 on this character and 30 elsewhere (bank or alts); hover it for the detail per character.

## Compare

Put several crafts side by side, with one quantity for all or one per recipe. Each reagent shows need, stock, missing and cost, and its share of the total; the cheapest craft is marked. Buttons: **+ Bench**, **+ List**, remove, **Remove all**.

![The comparison page](images/craft-bench/compare.jpg)

## On-screen list

A small movable window that stays up while you play (right-click the minimap button, or `/craftbench list`):

- the recipes you pin (**+ List** on a card), with - / + / remove and a play button that crafts;
- the materials you own against what is needed;
- its own search to add recipes on the fly.

![The on-screen list](images/craft-bench/onscreen-list.jpg)

## In the profession window and the chat

- On any profession window, **+ Bench** and **+ List** add the selected recipe (as many crafts as the window's quantity box).
- Shift-click an item to link it in chat.
- **Ctrl + Shift + click** a recipe sends it with its quantity and materials to the channel your chat box is open on, one line per material. With the chat box closed, you get a preview only you see.
- Enchants are listed under Enchanting.

![+ Bench and + List on the profession window](images/craft-bench/profession-window.jpg)

A recipe sent with Ctrl + Shift + click: the preview with the chat box closed, then sent to the guild channel.

![Preview only you see](images/craft-bench/mychat.jpg)

![Recipe sent to the guild channel](images/craft-bench/mychatguild.jpg)

## With OneForAll

OneForAll is not modified; Craft Bench only adds to it:

- a **Craft Bench** button on its skill-up assistant sends the plan to the bench (replace the list or add to it);
- each bench card shows how many guild members know the recipe; hover it for who (green online, grey offline).

## Two looks

The classic game frame, or a flat **dark skin** with a side menu for the pages. Switch with the button at the top right or `/craftbench skin`.

![Classic look](images/craft-bench/skins1.jpg)

![Dark skin](images/craft-bench/skins2.jpg)

## Commands

| Command | Effect |
|---|---|
| `/craftbench` or `/etabli` | Open / close the bench |
| `/craftbench list` | On-screen list |
| `/craftbench skin` | Classic / dark look |
| `/craftbench button` | Show / hide the minimap button |
