### Placeholders

    Using placeholders that require a custom scoreboard for every player
    while using some that require a lot of updating should be done with 
    care on large servers because this will be very CPU intensive.

`%PLAYERNAME%` will be replaced with the name of the player
who sees the scoreboard

`%PLAYERBALANCE%` will show the balance of the player, if you have installed an economy plugin, that uses the Sponge Economy API

`%PLAYERBALANCEWRAP%` will show the balance of the player in a parsed style like *1.2k* or *34.5m*

    Please note that the usage of `%PLAYERBALANCE%` and `%PLAYERBALANCEWRAP%`
    will give you an error in the console on 1.8 because the economy API is 
    not implemented in this version.

`%ONLINECOUNT%` will be replaced with the number of online players
    
`%COUNTDOWN%` will be replaced with the time left of the countdown. The time is wrapped into hours, minutes and seconds.

`%TPS%` will be replaced with the average ticks of the last 10 seconds. It will update every 10 seconds.

`%MTIME%` is the current time Minecraft. Updates every 8.35 seconds aka every 10 Minecraft-Minutes.

`%STIME%` is the time the server has. Updates every 60 seconds.


![Placeholders](https://github.com/byYottaFLOPS/EasyScoreboards/blob/master/screenshots/screenshot5_placeholders.png?raw=true)