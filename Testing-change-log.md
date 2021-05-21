This document covers technical changes made to Mappet over testing periods so that you could have an insight of what was broken in between dev-builds. 

When updating, **make sure to back up your worlds**!

## `-dev1` to `-dev2`

### Breaking changes

You need **to be aware of following changes** when updating from `-dev1` to `-dev2`:

* NPC ID was transferred to the state, so Matching NBT in kill objectives should be changed from `{NpcId:"%NPC_ID%"}` to `{State:{Id:"%NPC_ID%"}}`
* Most of the fields that accepted expressions were transformed into a hybrid between expressions and condition editor, so in case expressions went missing, you'll have to manually retype them from let's say `"dialogue_read(\"test\", subject)"` into `{Expression:"dialogue_read(\"test\", subject)",Mode:1}`

### New features

* Added custom objective messages to all quest objectives
* Added new state objective which allows give an objective when player or global state changes

### QoL

* Added additional handling to untie method:
    * When selected one node, it will untie all of its children nodes (connections from bottom side)
    * When selected two nodes, it will untie these two from each other
* Added display of quest, faction, crafting table, and other IDs when in creative mode
* Changed layout of NPC editor to be like in McLib

### Fixes

* Fixed crash when clearing or removing an item slot in crafting creative screen
* Fixed the label for `M` keybind saying remove selected
* Fixed `/mp data clearing` happens twice on players that were present 
* Fixed NPCs name being `entity.npc.name`
* Remove `mappet:npc` entity from the morph system
