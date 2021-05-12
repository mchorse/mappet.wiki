Quests is a mechanism for to make players do something for a reward. You can use this mechanism to either reward player with cool loot, or immerse players into the lore through stories using quest chains.

Players can view currently taken quests in the player journal (`J` key by default) screen, quests can be taken and completed either through [dialogues](./Dialogues) and quest chains (see below) and `/mp quest` [subcommands](./Commands#quest-commands).

Quests can be managed in [Mappet dashboard](./Mappet-dashboard). The second panel in the left sidebar opens quest editor.

## Editing

Once you pick or create a quest, you'd see an editor like this:

![Quest editor](https://i.imgur.com/D4sDyQ1.png)

### Quest's title and description

Those two are self explanatory, they are quest's title and description. Title allows you to summarize the quest's gist in a couple of words, while the description allows you to dive deeper into the details of the quest like providing the details of where, what, who and etc. 

They will appear somewhat like this in the dialogue quests view:

![Quests](https://i.imgur.com/wkDLz7Q.png)

#### Description's formatting

Within description field you can use some simple formatting. Inputting `\n` counts as a newline, so if you want to start a new paragraph, you'll need two newline breaks like `\n\n`.

You can also use `[` as a substitute to `§` (section) symbol to do color formatting as described in Minecraft wiki's [Formatting codes](https://minecraft.fandom.com/wiki/Formatting_codes) page.

**Note**: these are true at the moment of current alpha.

### Cancelable 

Cancelable toggle determines whether quest can be declined by the player in the player journal. If the quest is not cancelable, then the decline button will be unclickable:

![Decline button is grayed out](https://i.imgur.com/mcmf7Mi.png)

### Triggers

And finally, the the last quest options are accept, decline and complete [triggers](./Trigger). As the names state, these individual triggers will be triggered when player accepts a quest that was given to them via the command or they accept it from a dialogue, declined it through a command or from player journal, or completed the quest through commands or via dialogue.