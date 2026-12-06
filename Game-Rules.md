Game Rules
==========

*From Genesis. Genesis Hearts+ doesn't add game rules, but it changes one default (below).*

| Game Rule | Default | Type | What it does |
|---|---|---|---|
| `genesis:tiredness_rate` | `1` | Number | How many days until you're tired enough to sleep. Scales with `players_sleeping_percentage`. `0` turns off the sleep restriction. |
| `genesis:solace_campfire_radius` | `3.5` | Number | How close to a campfire you must be to get Solace. `0` turns Solace off. |
| `genesis:ocean_monument_radius` | `60` | Number | Search radius used for Elder Guardians in an Ocean Monument. |
| `genesis:reveal_elder_guardians` | `true` | Boolean | Makes nearby Elder Guardians glow after you kill one. |
| `genesis:respawn_resets_tiredness` | `false` | Boolean | Whether dying resets tiredness to 0%. |

Change them with `/gamerule <rule> <value>`.

Changed defaults
----------------

| Game Rule | Vanilla default | Genesis Hearts+ default | Why |
|---|---|---|---|
| `keep_inventory` | `false` | `true` | Cracked hearts are the death penalty, so losing your items as well would be a double penalty. |

This only applies to **new worlds**. You can still turn it off when creating the world or later with `/gamerule`.
