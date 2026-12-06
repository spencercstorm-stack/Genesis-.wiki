Enchanting
==========

Genesis Hearts+ replaces vanilla enchanting. There are no random rolls and no XP levels. You **learn** enchantments
from books and keep them forever in your **Arcane Codex**. You spend **Arcane Points** to learn higher levels, and then
put whatever you've learned on your gear **for free**.

Exploring is how you get better at it: books, points and the rare enchantments all come from structures, not farms.

The enchanting table
--------------------

Right-click an enchanting table to open it. (Sneak + right-click with an item in your hand still places blocks as
normal.) The screen has:

* an **item slot** for gear to enchant, an enchanted book to learn, or a plain book to research with;
* your **library** (the bookshelves around the table, see below);
* a **turn-in slot** where lapis and amethyst become points;
* a list in the middle that changes with what's in the item slot.

![The enchanting table with nothing in it](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_empty.png)

### Enchanting an item

Put in a tool, weapon or armor piece and its enchantments show up in groups. An axe, for example, gets a **Tool**
section (Efficiency, Fortune, Silk Touch), a **Weapon** section (Sharpness, Smite, Bane of Arthropods) and **General**
(Unbreaking, Mending).

| A sword | An axe (Tool and Weapon sections) |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_sword.png" width="440" alt="A sword in the enchanting table"> | <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_axe.png" width="440" alt="An axe in the enchanting table"> |

Each row shows:

| Part | Meaning |
|---|---|
| Checkbox | Tick it to put that enchantment on the item |
| Purple pips | How far you've learned it (e.g. 3 of 5) |
| `< IV >` | The level to put on, up to what you've learned and your library allows |
| `+70` button | Spend that many points to learn the next level |
| **MAX** | You've learned every level |
| Lock, "Find a book" | Not learned yet |
| Lock, "Treasure" | A rare enchantment that only comes from certain places |
| Red cross | Can't go with an enchantment you've already ticked (hover to see which) |

You can know Sharpness, Smite and Bane of Arthropods all at once, but only one of them goes on a single sword. The usual
vanilla rules for what goes together still apply.

Press **Enchant** to apply exactly what's ticked. It's **free**: you already paid when you learned it. You can change
an item's enchantments as often as you like. Enchantments already on an item can stay at their level even if you
haven't learned that level yourself, but you can't raise them past what you know.

Enchanting at the new table still counts as enchanting for Genesis, so it unlocks the **Arcane** age.

### Learning from books

Put an **enchanted book** in the item slot:

* **New enchantment:** press **Learn**. The book is used up and the enchantment goes into your Codex at **level I**.
* **Already known:** press **Convert** to turn it into **35 Arcane Points**.

| A new book | A book you already know |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_book_new.png" width="440" alt="Learning a new enchanted book"> | <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_book_known.png" width="440" alt="Converting a known book into points"> |

Books no longer have levels. A book only ever unlocks an enchantment, and higher levels are bought with points.
Only books teach enchantments; gear you find with enchantments on it doesn't teach you anything.

A pop-up shows the name of every enchantment you unlock while the table is open.

![The New enchantment unlocked pop-up](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_unlocked_popup.png)

Arcane Points
-------------

Points are shown at the top right of the table and in the [progress screen](In-Game-Guide). They're kept when you die.

| Source | Points |
|---|---|
| Lapis Lazuli (turn-in slot) | 1 each |
| Amethyst Shard (turn-in slot) | 2 each |
| Enchanted book you already know | 35 |
| First time a structure chest is opened, small (e.g. dungeon, mineshaft, village) | 5 |
| First time a structure chest is opened, medium (e.g. desert pyramid, buried treasure, trial chambers, fortress) | 10 |
| First time a structure chest is opened, big (stronghold library, ancient city, woodland mansion, end city, bastion treasure) | 20 |

Each chest pays once, to whoever opens it first. Mobs don't give points, so there's nothing to farm.

| Turning in lapis | Opening a structure chest |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_turn_in.png" width="440" alt="Lapis in the turn-in slot"> | <img src="https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/chest_arcane_points.png" width="440" alt="Arcane Points for opening a chest"> |

### Level costs

The **last level of any enchantment always costs 120**. The levels below it get cheaper:

| Enchantment's top level | Level II | Level III | Level IV | Level V |
|---|---|---|---|---|
| V (Efficiency, Sharpness, Power...) | 15 | 35 | 70 | 120 |
| IV (Protection, Feather Falling...) | 35 | 70 | 120 | |
| III (Unbreaking, Fortune, Looting...) | 70 | 120 | | |
| II (Knockback, Punch...) | 120 | | | |

Level I always comes from a book, the Novice gift or research.

Your library
------------

Bookshelves around the table decide the **highest level you can put on** an item. Every bookshelf within **7 blocks**
of the table counts, from **1 block below to 4 blocks above** it. A **full chiseled bookshelf** (all six books) counts
as **2**. Shelves don't need a clear line to the table.

| Shelves | Highest level |
|---|---|
| 0 | I |
| 15 | II |
| 30 | III |
| 50 | IV |
| 70 | V |

The table shows how many shelves you have, a bar, and how many more you need for the next level ("8 more for IV").
Hover over it for the rules. Bigger libraries also send more runes flying to the table.

![The library tooltip](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_library_tooltip.png)

 The count is taken when you open
the table, so reopen it after building.

Getting started
---------------

### Novice gift

The first time you open an enchanting table you get one enchantment **free**. Pick one of **Efficiency, Unbreaking,
Protection, Sharpness or Power** and it goes into your Codex at level I.

![The Novice gift](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_novice_gift.png)

### Research

Put a **plain book** in the item slot to research. It uses up the book and some points and gives you a **random basic
enchantment you don't know yet**. The screen lists all 15 that research can give, with a tick next to the ones you
already know.

![The research screen](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/table_research.png)

| Research can give |||
|---|---|---|
| Efficiency | Unbreaking | Sharpness |
| Smite | Bane of Arthropods | Protection |
| Fire Protection | Blast Protection | Projectile Protection |
| Feather Falling | Knockback | Power |
| Punch | Lure | Luck of the Sea |

Each research costs **15 more** than the last: **25, 40, 55, 70, 85**, then **100** from then on. Once you know all 15,
research is done.

Everything else (Fortune, Silk Touch, Looting, Fire Aspect, Sweeping Edge, Thorns, Respiration, Aqua Affinity, Depth
Strider, Infinity, Flame, the crossbow, trident and mace enchantments, and all treasure) **only comes from books you
find**.

Where books come from
---------------------

Structure chests have an **extra 35% chance** of an enchanted book: dungeons, mineshafts, stronghold libraries and
corridors, desert pyramids, jungle temples, woodland mansions, ancient cities, shipwreck and buried treasure, bastion
treasure, end cities, pillager outposts, big underwater ruins and igloos.

### Treasure enchantments

These only show up in their own places. Anywhere else, a book that would have had one gets a normal enchantment instead.

| Enchantment | Where |
|---|---|
| Mending | Ancient City |
| Swift Sneak | Ancient City |
| Soul Speed | Bastion Remnant, piglin bartering |
| Frost Walker | Underwater Ruins, Shipwrecks |
| Wind Burst | Trial Chambers |

Other changes
-------------

* **Librarians** no longer sell enchanted books. Those trades become bookshelves, lanterns, name tags, clocks or
  compasses instead.
* **Clerics** no longer sell lapis. That trade becomes 4 glowstone dust for 1 emerald.
* The **anvil** can't put enchantments onto items. It still renames and repairs.

![The anvil refusing an enchanted book](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/anvil_blocked.png)

Checking your Codex
-------------------

The **Arcane Codex** tab of the [progress screen](In-Game-Guide) (press **G**) lists every enchantment you've learned
and its level, your points, your research progress and how many enchantments are still out there to find. You don't
need to put an item in the table to see what you know.

![The Arcane Codex tab](https://raw.githubusercontent.com/wiki/spencercstorm-stack/Genesis-/images/guide_arcane_codex.png)
