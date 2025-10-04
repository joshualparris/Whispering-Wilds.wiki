

```markdown
# Commands

All commands are lowercase; arguments are space-separated. Most work anywhere; some are context-sensitive.

---

## Core

| Command | What it does | Example |
|---|---|---|
| `help` | List commands. | `help` |
| `look` | Describe the current room, items, NPCs, exits. | `look` |
| `map` | ASCII minimap (legend at bottom). | `map` |
| `stats` | Show HP, gear buffs; also XP/bandages/status if unlocked. | `stats` |
| `inv` | Inventory + materials + equipped summary. | `inv` |
| `quit` | Exit the game. | `quit` |

---

## Movement

| Command | What it does | Example |
|---|---|---|
| `move n/s/e/w` | Move in a direction. Alias: `go`. | `move e` |
| — | Some exits are locked or require items/flags. | Use the key **at** the gate. |

> Encounters may trigger after moving in the Wilds.

---

## Interaction

| Command | What it does | Example |
|---|---|---|
| `take <item>` | Pick up an item in the room (id, name, or substring). | `take key` |
| `drop <item>` | Drop an item you’re carrying. | `drop apple` |
| `use <item>` | Use or consume an item you have. | `use rust_key` (at the Gate) |

**Special uses**  
- `use rust_key` — unlocks the East Gate when you’re standing at it.  
- `use apple` — heals 1 HP.  
- `use meal` / `use cooked fish` — heals more (crafted at camp).  
- *(If crafted)* `use glow_tonic` — cures **poison**.

---

## Gear & Loadout

| Command | What it does | Example |
|---|---|---|
| `equip <item>` | Equip weapon/armor/trinket (swaps out old gear). | `equip rust dagger` |
| `unequip <slot|item>` | Unequip by slot or item name. | `unequip armor` |

> Gear modifies ATK/DEF shown in `stats`.

---

## Combat & Survival

| Command | What it does | Example |
|---|---|---|
| `attack` | Attack the current foe (when in an encounter). | `attack` |
| `rest` | Recover HP (blocked during encounters). | `rest` |
| `bandage` | Spend a bandage: heal a bit & cure **bleed**. | `bandage` |

**Statuses** (decay over turns; shown in `stats`):  
- **bleed**: 1 dmg/turn → cured by `bandage`.  
- **poison**: 1 dmg/turn → cured by **Glowcap Tonic**.  
- **chill**: 2 dmg/turn; **Reed Cloak** reduces chill damage by 1.

---

## Forage, Craft, Trade (Part 3+)

| Command | What it does | Example |
|---|---|---|
| `forage` | Find **fiber**/**herb** (RNG). | `forage` |
| `craft bandage` | Convert fiber → bandage (stored in Part 2). | `craft bandage` |
| `buy <item>` | Buy if you have enough gold. | `buy bandage` |
| `sell <item>` | Sell items/materials you hold. | `sell herb` |

> If your build has it: `craft glow_tonic` (needs **glowcap**) to cure **poison**.

---

## Journal, Options, Save/Load (Part 4)

| Command | What it does | Example |
|---|---|---|
| `note <text>` | Add a journal entry. | `note Found a tower north of the verge.` |
| `journal` | List journal entries. | `journal` |
| `erase <n>` | Remove entry number *n*. | `erase 2` |
| `options hardmode on/off` | Toggle difficulty flag. | `options hardmode on` |
| `save` | Prints a **SAVE CODE** (copy it). | `save` |
| `load <code>` | Restore from a saved code. | `load <paste-code>` |

---

## Encounters & Lore (Part 5)

| Command | What it does | Example |
|---|---|---|
| `hunt` | Force an encounter if possible. | `hunt` |
| `bestiary` | List creatures you’ve seen. | `bestiary` |
| `lore <name>` | Lore for a known creature. | `lore Whisper Wolf` |

---

## Dialogue & Quests (Part 6)

| Command | What it does | Example |
|---|---|---|
| `talk <npc>` | Start dialogue if the NPC is here. | `talk caretaker` |
| `say <n>` | Choose a dialogue option. | `say 5` |
| `quests` | List quests and progress. | `quests` |
| `accept <quest_key>` | Accept an offered quest. | `accept heal_grove` |
| `turnin <quest_key>` | Turn in when requirements met. | `turnin heal_grove` |

---

## Frontier Activities & Side Quests (Part 7)

| Command | Where | What it does |
|---|---|---|
| `fish` | Moonlit Lake | Catch **fish** (rare chance for **lost_ring**). |
| `mine` | Abandoned Mine | Gain **ore** (sometimes **coal**). |
| `harvest` | Hut / Tower / Mine | Gather **glowcap** (chance varies). |
| `cook` | Ranger Camp | Cook a fish → **Cooked Fish (meal)**. |
| `camp` | Anywhere (better at Camp) | Rest (more HP at the campfire). |
| `give <item/mat> <npc>` | At their location | Hand in quest items or sell ring to Trader. |

**Side quest keys**:  
- `accept angler_aid` (Trader, needs **fish x2**, rewards gold/XP)  
- `accept mine_matters` (Ranger, needs **ore x2**)  
- `accept hermit_glow` (Hermit, needs **glowcap x3**)  
- *(Optional in some builds)* `accept tower_riddle` (Tower, needs **coal x1**)

You can also `turnin angler_aid` directly if you have enough fish (mats or inventory).

---

## Map Legend

```

@ = you
· = visited
? = known (unvisited)
(blank) = off-map

```

---

## Tips

- Use keys/items **in the right place** (e.g., `use rust_key` while standing at the Gate).
- After moving in the Wilds, be ready—encounters can trigger automatically.
- `stats` is your friend: it shows ATK/DEF from gear and any status timers.
- Save often. The printed **SAVE CODE** fully restores your run.

---

See also: [[Quick Start]] · [[World & Locations]] · [[Crafting & Items]] · [[Quests]]
```
