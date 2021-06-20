This document covers technical changes made to Mappet over testing periods so that you could have an insight of what was added, changed, fixed and most importantly broken in between dev-builds. 

When updating, **make sure to back up your worlds**!

# `-dev2` to `-dev3`

## 🔨 Breaking changes

List below of **possibly** breaking changes:

* [Triggers](./Trigger) were refactored to use block based design (like [conditions](./Conditions)) which possibly could break any configuration of existing triggers, there is backward compatibility code, but I can't guarantee it will work 100% of the time

## 🥵 New features 

* [Added an ability to import](./Mappet-sound-events) `.ogg` sounds by placing them into `config/mappet/sounds/`, they will be available after resource pack reloading (i.e. `F3 + T`) as sound events `mp.sounds:...`
* Added sound event option to Reaction nodes, so a sound event will be played when the player opens a dialogue or advances to the next reaction
* Added `mpe` [target selector](./Mappet-target-selectors#mpe-selector) that allows to use very primitive math expressions to target entities with specific states
* Added [basic scripting API and script editor](./Scripts)
* Added [Write state options](./Region-block#write-state) to region block
* Added support of multiple [shapes](./Region-block#shapes) to region block
* Added [states](./States) to NPCs
* Added [entity condition block](./Conditions#entity-block) with multiple options to check against
* Added `Is true`, `Is false` and [expression](./Conditions#expression-comparison) comparison modes
* Added global triggers and [server settings](./Server-settings) dashboard panel
    * On chat message, when player sends a message in the chat (not command though)
    * On block break, when player breaks a block
    * On block place, when player places a block
    * On server load, when server gets loaded
    * On server tick, when server updates logic
    * On player log in, when player logs in on the server (or opens the world)
    * On player left click, when player left clicks in the air
    * On player right click, when player right clicks in the air
* Added [delay](./Trigger#delay) to trigger blocks
* Added Event, Dialogue and Script nodes to [events](./Events) and [dialogues](./Dialogues)
* Added [allow retake, auto accept and condition options](Quest-chains#quest-node) to quest chain's quest nodes
* Added an ability to cancel default behavior of triggers from events and scripts
* Changed [trigger](./Trigger) to block based design (same as condition editor)

## 💡 QoL

* Added Player and NPC [target selectors](./Conditions#targeting) in condition blocks
* Added `subject_name`, `object_name` `player`, `player_name`, `npc` and `npc_name` [variables](./Events#event-context)
* Added [Instant option](./Quests#instant) to quests
* Added NPC peaceful damage option
* Added an ability to [spawn NPCs with an NPC tool without selecting a template](./NPC-tool#getting-an-npc-tool)
* Added update frequency option to [emitter](./Emitter-block#update-frequency) and [region](./Region-block#update-frequency) blocks
* Added rename, copy and paste context menu items to states overlay panel
* Added crafting recipe hotkeys to F9 keybind list
* Added option argument `dimension_id` to [world expression functions](./Expressions#world-functions)
* Added an ability to store strings in [states](./States)
* Changed `/mp quest decline` tab competition to show only player's available quest list (instead of global list)
* Changed region blocks to throw back players who try to enter non passable region block (instead of teleporting)
* Moved event hotkeys to [server settings](./Server-settings) and renamed them to **trigger hotkeys**

## 🩹 Fixes

* Fixed target selectors within not working in region blocks relative to their block position
* Fixed first condition block's inverse option didn't work
* Fixed leash not rendering on NPCs
* Fixed command and scripting compatibility with server plugin APIs (at least Mohist)
* Fixed debug rendering of emitter and region blocks flickering
* Fixed name tag items not working with NPCs
* Fixed morph picker not responding when opened in multiple places
* Fixed expressions couldn't use non-latin characters for strings

# `-dev1` to `-dev2`

## 🔨 Breaking changes

You need **to be aware of following changes** when updating from `-dev1` to `-dev2`:

* NPC ID was transferred to the state, so Matching NBT in kill objectives should be changed from `{NpcId:"%NPC_ID%"}` to `{State:{Id:"%NPC_ID%"}}`
* Most of the fields that accepted expressions were transformed into a hybrid between expressions and condition editor, so in case expressions went missing, you'll have to manually retype them from let's say `"dialogue_read(\"test\", subject)"` into `{"Expression":"dialogue_read(\"test\", subject)","Mode":1}` within JSON files.
* [Quest chain nodes](./Dialogues#quest-chain-node) now provide the ID (instead of NPC's ID or `[subject_id]`) that should be used by quest nodes within a quest chain to [compare quest provider/receiver](Quest-chains#mechanics).
* Due to changes done to dialogue reading (it was the state would be written when player opens a dialogue), you need to go and to [toggle **Mark read** of every end Reaction nodes](./Dialogues#dialogue-reading) to all dialogues

## 🥵 New features 

* Added [custom objective messages](./Quests#custom-objective-messages) to all quest objectives
* Added new [state objective](./Quests#state-objective) which allows give an objective when player or global state changes
* Added [support of expression parsing](./Dialogues#content-expressions) within dialogue reactions and phrases
* Added [condition editor](./Conditions) with following condition blocks:
    * **Quest** block, it allows to check for quest on specific player being complete, present or not present
    * **State** block, it allows to check the value of the state
    * **Dialogue** block, it allows to check whether a dialogue (or its sub dialogue) was read
    * **Faction** block, it allows to check faction state of a player
    * **Item** block, it allows to check inventory of a player
    * **Condition** block, it allows to nest conditions
    * **World time** block, it allows to check world's time
* Added a toggle [to disallow user closing dialogue](./Dialogues#disallowing-player-to-close-the-dialogue) until they reach the end
* Added an option to reaction dialogue nodes to [mark reading of the dialogue](./Dialogues#dialogue-reading) (writing to states)
* Added [event hotkeys](./Server-settings#trigger-hotkeys) which allow to trigger events when a player presses a key
* Added [checker](./Checker) component which is a hybrid between [expressions](./Expressions) and [conditions](./Conditions)

## 💡 QoL

* Added **Mark entry node** context menu item to node graph
* Added additional handling to untie method:
    * When selected one node, it will untie all of its children nodes (connections from bottom side)
    * When selected two nodes, it will untie these two from each other
* Added display of quest, faction, crafting table, and other IDs when in creative mode
* Added an ability to drag and drop node connections from top and bottom of nodes
* Added **Sort input nodes left-to-right** context menu and keybind in node editor to sort children node indices from left-to-right
* Added labels and animations to call user for action
* Added modal pickers to most of the fields to pick quest, dialogue, event, faction, quest chain and crafting table IDs without having to input them manually
* Added colors and shadows to some context menus
* Added ability to copy/paste crafting tables, quests, events, dialogues, NPCs, factions and quest chains by right clicking on the ID list on the right
* Added **Edit in fullscreen...** context menu to some text fields (like Quest's description, Content of reaction and reply nodes, or any other text fields where a lot of text could be edited)
* Added OP checks for creative editing
* Added an ability to use color formatting in quest titles
* Changed layout of NPC editor to be like in McLib
* Changed trigger layout to be more compact and intuitive
* Changed scrolling speed in some modals
* Changed dialogue to allow only reaction with no replies, quests or crafting (user may close the screen with Escape afterwards)
* Changed [NPC tool](./NPC-tool#spawning-and-editing-npcs) to:
    * Right click on ground to place NPC from the NPC and state configuration, and edit it immediately
    * Sneak + right click on an NPC to remove NPC
    * Sneak + right click on ground to place NPC from the NPC and state configuration
* Changed Matching NBT to partially check child compound tags instead of fully
* Improved multiplayer editing (locking editing of specific data when another player edits it)
* Moved NPC ID, unique (still not used) and path finding distance properties to NPC state
* Moved NPC states editing to a separate modal

## 🩹 Fixes

* Fixed crash when clearing or removing an item slot in crafting creative screen
* Fixed the label for `M` keybind saying remove selected
* Fixed `/mp data clearing` happens twice on players that were present 
* Fixed NPCs name being `entity.npc.name`
* Fixed NPC `follow` property not working with player usernames
* Fixed crafting triggers not working with dialogue's context
* Fixed missing data when editing in Mappet dashboard screen
* Remove `mappet:npc` entity from the morph system
