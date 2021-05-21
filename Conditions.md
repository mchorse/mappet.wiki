Conditions is a Mappet mechanism that allows to check something, kind of like [expressions](./Expressions) do, but using GUI and blocks. If you're not good with coding, you may try using conditions instead of expressions.

Conditions are available in every [checker](./Checker) component.

## Editing

When a checker component is toggled in a condition state (when **Edit condition...** button is present) click on the **Edit condition...** button and it will open condition editor modal:

![Empty condition editor](https://i.imgur.com/jEvG8cJ.png)

By right clicking where it says **Right click here...** and **Add a condition...** will allow you to add a condition. Try adding a World time condition block. After adding on the left you would see condition block list and condition block editor on the right.

![Condition editor](https://i.imgur.com/mzJFtFx.png)

By right clicking you can also remove and copy/paste conditions. If you have multiple condition blocks in the list you can sort by drag and dropping.

### Condition blocks

At the moment of writing of this documentation, condition editor supports following condition blocks:

* **Quest** condition block, this block allows to check whether player(s) (or the world) has no quests, in-progress quests or completed [quests](./Quetst).
* **State** condition block, this block allows to compare a [state](./States) of a player or of the world.
* **Dialogue** condition block, this block allows to check whether a player read [dialogue](./Dialogues).
* **Faction** condition block, this block allows to check player's relationship with a [faction](./Factions).
* **Item** condition block, this block allows to check whether a player holds, equips or has an item in the inventory.
* **World time** condition block, this block allows to check world's time.
* **Condition** condition block, this block allows to setup nested conditions.

### Quest block

In a quest block, you can pick [quest](./Quests)'s ID, the completion state (absent, present or completed) and the target player (see below for more information about [target](./Conditions#targeting)).

### State block

In a state block, you can pick the key of a [state](./States), target where to look for the state (see below for more information about [target](./Conditions#targeting)) and comparison mode (see below for more information about [comparison modes](./Conditions#comparison)).

### Dialogue block

In a dialogue block, you can pick [dialogue](./Dialogues)'s ID, the [marker ID](./Dialogues#dialogue-reading) and the target player (see below for more information about [target](./Conditions#targeting)).

### Faction block

In a faction block, you can pick [faction](./Factions)'s ID, faction comparison mode, the target player (see below for more information about [target](./Conditions#targeting)) and comparison mode (see below for more information about [comparison modes](./Conditions#comparison))

Faction comparison mode can be:

* **Aggressive** checks whether attitude towards found player is aggressive.
* **Passive** checks whether attitude towards found player is passive.
* **Friendly** checks whether attitude towards found player is friendly.
* **Score** checks faction scare of the found player using [comparison mode](./Conditions#comparison).

### Item block

In an item block, you can pick any item stack, item comparison mode and the target player (see below for more information about [target](./Conditions#targeting)).

Item comparison mode can be:

* **Held (hands)** checks whether the player must hold in hands (stack count isn't accounted for).
* **Equipment (armor)** checks whether the player has an item stack equipped in an armor slot (i.e. helmet, chestplate, leggings or feet).
* **Inventory** checks whether the player has an item stack in the inventory.

### World time block

In a world time block, you can pick time condition mode, and range (but only if time condition range is **Range**).

Time condition mode can be:

* **Is day?** checks whether it's day in the world (`0` — `12000`).
* **Is night?** checks whether it's night in the world (`12000` — `24000`).
* **Range** checks whether world's time is between minimum (the left field) and maximum (the right field).

## Targeting

In most condition block editors, there is Target button which allows to toggle between different targeting modes.

* **Global** targets the world/server.
* **Subject** targets the subject entity in [event's context](./Events#event-context).
* **Object** targets the object entity in [event's context](./Events#event-context).
* **Selector** targets one player by given [target selector](https://minecraft.fandom.com/wiki/Commands) (if target selector finds more than one player it return voids the check of the block).

## Comparison

In some condition block editors, there is Comparison module which allows setup comparison of `found` value. The value field allows to set the `target` value against which the comparison will be evaluated. Consider that `found` and `target` are variables, then comparison operators will work like this:

* `found <  target` (`<`), true if `found` is less than `target`
* `found <= target` (`<=`), true if `found` is less than or equals to `target`
* `found == target` (`==`), true if `found` equals to `target`
* `found >= target` (`>=`), true if `found` is greater than or equals to `target`
* `found >  target` (`>`), true if `found` is greater than `target`