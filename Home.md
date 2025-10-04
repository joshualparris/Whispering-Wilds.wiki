Welcome to the Whispering-Wilds wiki!

````markdown
# Whispering-Wilds Wiki

A tiny, extensible, single-file Python text adventure. Read it, run it, mod it.

---

## Quick start

```bash
python3 game.py
````

In game:

```
help
look
take key
move e
use rust_key
move e
map
```

---

## What you can do

* Explore rooms, talk to NPCs, and loot items.
* Equip **weapon / armor / trinket** for ATK/DEF bonuses.
* Forage, craft, trade, and chase lightweight quests.
* Fight simple encounters with status effects (bleed/poison/chill).
* Keep notes, tweak options, and **save/load** via a Base64 code.

---

## Core commands (cheat sheet)

```
help | look | map | stats | inv
move n/s/e/w   (or: go n/s/e/w)
take <item>    | drop <item> | use <item>
equip <item>   | unequip <slot|item>
talk <name>    | say <n>

attack | rest | bandage
forage | craft <thing> | buy <item> | sell <item>
note <text> | journal | erase <n> | options hardmode on/off
save | load <code>

bestiary | lore <creature>
fish | mine | harvest | cook | camp
accept <quest_key> | turnin <quest_key>
give <item/mat> <npc>
```

---

## Places & people

* **Sanctum** (Caretaker) → your safe start.
* **Wilds** → random encounters & gathering.
* **Moonlit Lake** → `fish` (rare ring drop).
* **Abandoned Mine** → `mine` ore/coal.
* **Ranger Camp** → `camp` (strong rest), `cook` fish.
* **Hermit’s Hut** → `harvest` glowcaps.
* **Trader’s Post** → turn in fish, light shop talk.
* **Old Watchtower** → a whispering riddle quest.

---

## Crafting & cures

* `craft bandage` (cost: 1 **fiber**) → heals a bit, **cures bleed**.
* **Glowcap tonic** (1 **glowcap**) → `use glow_tonic` to **cure poison**.
* `cook` at the camp: 1 fish → **Cooked Fish** (`use` heals +4 HP).
* **Reed Cloak** reduces **chill** damage over time.

---

## Quests (keys)

* `heal_grove` — bring **2 herb** to the **Caretaker**.
* `angler_aid` — bring **2 fish** to the **Trader**.
* `mine_matters` — bring **2 ore** to the **Ranger**.
* `hermit_glow` — bring **3 glowcap** to the **Hermit**.
* `tower_riddle` — bring **1 coal** to the **Old Watchtower**.

Use `accept <key>`, gather, then `turnin <key>` (or `give <mat> <npc>` where noted).
`quests` shows progress (with material counters).

---

## Save & options

* `save` prints a **SAVE CODE** (Base64). Copy it somewhere safe.
* `load <code>` restores your run.
* `options hardmode on/off` if you want a spikier ride.

---

## Modding in a minute

The file is split into “Parts” (1→7). Each part **chains** command handling:

```python
prev = globals().get("ext_handle_command")
def my_ext(cmd, args, game):
    # handle your new commands here
    return prev(cmd, args, game) if prev else False
ext_handle_command = my_ext
```

Add rooms via `Room(...)`, `world.add_room(...)`, and `link(...)`.
Place items in `room.items`. Put new (x,y) map coords in `_init_positions()`.

---

## Next pages

* [[Quick Start]]
* [[Commands]]
* [[World & Locations]]
* [[Crafting & Items]]
* [[Encounters & Status]]
* [[Quests]]
* [[Saving & Options]]
* [[Modding Guide]]
* [[Changelog]]

Happy wandering.
