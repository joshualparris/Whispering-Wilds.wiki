
````markdown
# Quick Start

Spin up **Whispering-Wilds** in a couple of minutes. No deps, just Python.

---

## 1) Prerequisites

- **Python 3.9+** (3.10+ recommended)
- A terminal (macOS/Linux: Terminal; Windows: PowerShell)

Check your version:

```bash
python3 --version   # macOS/Linux
py --version        # Windows
````

---

## 2) Get the game

Download the single file and name it **`game.py`** (or clone the repo).

```bash
git clone https://github.com/joshualparris/Whispering-Wilds.git
cd Whispering-Wilds
```

---

## 3) Run it

```bash
python3 game.py     # macOS/Linux
py game.py          # Windows
```

You’ll see:

```
Welcome to the Whispering Wilds. Type 'help' for commands.
```

---

## 4) First five minutes (guided)

Copy/paste these in order:

```
look
take key
move e
use rust_key
move e
look
map
stats
```

Then try a loop of basics:

```
forage
craft bandage
inv
equip rust dagger
attack
rest
```

> Tip: `help` shows all commands. `stats` shows HP/gear buffs (ATK/DEF).

---

## 5) Core controls (mini-cheat sheet)

```
look | map | stats | inv
move n/s/e/w        (or: go n/s/e/w)
take <item> | drop <item> | use <item>
equip <item> | unequip <slot|item>
talk <name> | say <n>

attack | rest | bandage
forage | craft <thing> | buy | sell
note <text> | journal | erase <n> | options hardmode on/off
save | load <code>

bestiary | lore <creature>
fish | mine | harvest | cook | camp
accept <quest_key> | turnin <quest_key> | give <item/mat> <npc>
```

---

## 6) Your first quest

At the **Sanctum**, talk to the Caretaker and accept:

```
talk caretaker
say 5
accept heal_grove
forage
forage
quests
turnin heal_grove
```

---

## 7) Save & load

* `save` prints a **SAVE CODE** (Base64). Copy it somewhere safe.
* `load <code>` restores exactly where you left off.

Example:

```
save
# ...copy the printed code...
load <paste-your-code-here>
```

---

## 8) Troubleshooting

* **“python3 not found” (Windows):** use `py game.py`.
* **Nothing happens when I move east at the gate:** make sure you `use rust_key` **at** the Gate room.
* **Terminal shows weird characters:** switch to a Unicode-friendly font/terminal.
* **Crash after editing code:** undo your last change, or pull fresh from `main`.

---

## 9) Next steps

* [[Home]]
* [[Commands]]
* [[World & Locations]]
* [[Crafting & Items]]
* [[Encounters & Status]]
* [[Quests]]
* [[Saving & Options]]
* [[Modding Guide]]

```