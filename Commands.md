You can begin every command with either `/esb` or `/easyscoreboard`. They will do the exact same thing.

### Scoreboard

The main command to edit the scoreboard is `/esb set <Line> <Text>`.

`<Line>` is the line of the scoreboard and can be anything between 0 and 15. The line 0 is the title of the scoreboard.

`<Text>` Is the text the line will contain. To use spaces in the text us quotation marks e.g. `"Welcome to the server"`. The text can contain color and style codes and placeholders. To use multiple colors and styles separate the single parts with semicolons (;) e.g. `/esb set 0 "&l&aWelcome; &6to the server"`

`/esb clear` will clear the complete scoreboard. Use this command with caution as there is no way to get your scoreboard back.

`/esb hide` hides the scoreboard from the player who uses this command. This can be useful if the scoreboard is used as a way to show a tutorial to new players.

`/esb show` shows the scoreboard to the player who uses this command. 

`/esb showall` shows the scoreboard to all players (except if they are on the list of players that don't receive the scoreboard because they used `/esb hide`)

`/esb hideall` hides the scoreboard from all players without exceptions


### Countdown
On top of the scoreboard EasyScoreboard also delivers a complete countdown system. You can only run one countdown at the time per server. To set a new countdown use the following command:

`/esb countdown set <Seconds> <Command>`

    The `<Command>` will be executed after the countdown is over.
    You can to anything from writing in the chat over placing a block to summon a monster.
    If you want to use quotation marks (") in the command, just replace them with
    single quotation marks (')


`/esb countdown xp <true/false>` Choose if the countdown should be shown in the experience bar of the players.

    Using the XP countdown is not recommended for countdowns larger than a few 
    minutes as this countdown wont be seperated in hours, minutes and seconds.

`/esb countdown chat <true/false>` Choose if there should be a countdown in the chat.

`/esb countdown title <true/false>` Choose if there should be a countdown in the form of titles.

    The countdown in the title and in the chat will be shown like this:
    
    Notification for every hour if the remaining time is larger than 3600 seconds (1 hour)
    Notification for every 10 minutes if the remaining time is beetwen 600 seconds and 3600 seconds (10 and 60 minutes)
    Notification for every minute if the remaining time is beetwen 60 seconds and 600 seconds (1 and 10 minutes)
    Notification for every 10 seconds if the remaining time is beetwen 10 and 60 seconds
    Notification for every second if the remaining time is smaller than 5 seconds


`/esb countdown start` starts the countdown.

`/esb countdown stop` stops the countdown. If you run start afterwards it will continue at the time it stopped.

`/esb countdown reset` resets the countdown to the time defined.

When you restart the server the countdown will stop and reset itself.

### Other

To reload the config file, just use the Plugin reload command from Sponge: `/sponge plugins reload`. 
If you made any changes to the config file these will be applied instantly.
