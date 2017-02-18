The config file can be found in config/de_yottaflops_easyscoreboard.conf

***
This is an example of a config file:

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
    }

***

## Lines
As the number you can use any, well any number, or a placeholder that returns a number.

In the scoreboard the lines are sorted by the number/score, with the highest score on the top.

The line with the score -1 will be used as a title.


In the text part of the line you can use texts, placeholders, colors, styles.