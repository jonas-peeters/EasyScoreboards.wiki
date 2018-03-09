The config file can be found in config/de_yottaflops_easyscoreboard.conf

***

## This is example config showing how to use placeholders as the line number:

    scoreboard {
        countdown {
            chat=true
            command="say The countdown is over"
            time=11
            title=true
            xp=false
        }
        hideFor=" "
        lines=[
            "number=%TPS%, text=TPS:",
            "number=-1, text=Hello %PLAYERNAME%",
            "number=%ONLINECOUNT%, text=Players online:"
        ]
        showForAll=true
        tabFooter=""
        tabHeader=""
        tabRemovePlayerNames=false
    }

Result:

![](https://github.com/byYottaFLOPS/EasyScoreboards/blob/master/screenshots/screenshot_6.png)

***

## And here is another example config using some placeholders from the PlaceholderAPI:

    scoreboard {
        countdown {
            chat=true
            command="say The countdown is over"
            time=11
            title=true
            xp=false
        }
        hideFor=" "
        lines=[
            "number=-1, text=&aHello %player_name%",
            "number=9, text=&5Welcome to the; &ese;&6rv;&cer",
            "number=8, text=--------------------",
            "number=7, text=&aTime Played:",
            "number=6, text=    %player_time_played%",
            "number=5, text=--------------------",
            "number=4, text=&aPlayers Online:",
            "number=3, text=    %server_online%",
            "number=2, text=--------------------",
            "number=1, text=&aCountdown:",
            "number=0, text=    %COUNTDOWN%",
        ]
        placeholderUpdateTicks=20
        showForAll=true
        tabFooter=""
        tabHeader=""
        tabRemovePlayerNames=false
    }

Result:

![](https://github.com/byYottaFLOPS/EasyScoreboards/blob/master/screenshots/Result.png)

***

## Example for the tab bar:

    scoreboard {
        countdown {
            chat=true
            command="say The countdown is over"
            time=11
            title=true
            xp=false
        }
        hideFor=""
        lines=[]
        placeholderUpdateTicks=20
        showForAll=true
        tabFooter=""
        tabHeader="&l&6Welcome;&l&d %player_name%;\n&ato the;&a&l best;&a server in the world\n\n;With this feature you can basically write\n whatever you want into the tab bar. ;\n\n&a(These things are so stylish!)"
        tabRemovePlayerNames=true
    }

Result:
![](https://raw.githubusercontent.com/byYottaFLOPS/EasyScoreboards/master/screenshots/screenshot6_tabbar.png)

***

## Lines
As the number you can use any, well any number, or a placeholder that returns a number.

In the scoreboard the lines are sorted by the number/score, with the highest score on the top.

The line with the score -1 will be used as a title.


In the text part of the line you can use texts, placeholders, colors, styles.