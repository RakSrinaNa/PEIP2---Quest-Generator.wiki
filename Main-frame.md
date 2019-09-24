This main par of this program will be seen in the main frmae. This one looks like this:

![Main frame](https://raw.githubusercontent.com/RakSrinaNa/PEIP2---Quest-Generator/master/wiki/frame1.png)

There is three major parts:
* The top bar where some commands are present.
* The top part contains some controls.
* The bottom parts is where the quest is displayed.

## Quest display

For the quest display, each color represent an action to do with its possible subactions. When the quest just started, you will see only the first action you have to do, and the rest will appear when you complete each step.

To mark an action as done there is two ways:
* Change the state of it manually by clicking on its icon:
  * Done status: <img src="https://raw.githubusercontent.com/RakSrinaNa/PEIP2---Quest-Generator/master/src/main/resources/jfx/images/done.png" alt="Done icon" width="16">
  * Not done status: <img src="https://raw.githubusercontent.com/RakSrinaNa/PEIP2---Quest-Generator/master/src/main/resources/jfx/images/not_done.png" alt="Not done icon" width="16">
* Use the event frame as described [here](https://github.com/RakSrinaNa/PEIP2---Quest-Generator/wiki/Event-frame).

Further more you can see arrows next to some actions. Those are simply used to hide a block or not:
* <img src="https://raw.githubusercontent.com/RakSrinaNa/PEIP2---Quest-Generator/master/src/main/resources/jfx/images/opened.png" alt="Not done icon" width="16"> shows an opened action.
* <img src="https://raw.githubusercontent.com/RakSrinaNa/PEIP2---Quest-Generator/master/src/main/resources/jfx/images/closed.png" alt="Not done icon" width="16"> shows a closed action.

## MenuBar
The lower parts can be used to manipulate a bit the displayed data:
* `Events frame` will bring you the [event frame](https://github.com/RakSrinaNa/PEIP2---Quest-Generator/wiki/Event-frame) to simulate game events.
* `Reload quest` will generate a new quest and show it in the frame.
* `Export` will export the current displayed quest as a picture in the same folder as the JAR file.
* `Switch presentation mode` will change the presentation mode. Printing all the quest or only the actions done with the one need to be done.
* `Switch debug mode` will activate or not further informations on an action including its ActionExecutor class, objectives paths...

##Commands
* The slider allow you to change the value of the maximum depth when generation a quest. You'll have to generate a new quest to see its effects.
* The `Reload quest` button will generate a new quest and show it in the frame.

## Keyboard commands

* `CTRL+D` will switch debug mode ON/OFF, allowing to display more informations.
* `CTRL+P` will switch the presentation mode ON/OFF.
* `CTRL+R` will generate a new quest.
* `CTRL+S` will export the quest.
* `CTRL+E` will bring you the event frame.

## Arguments

* `--debug` will turn debug mode on at start.
* `--dev` will turn off the presentation mode at start.

## Exports

Exports will be saved in the same directory as the JAR file. You can export it in three formats:
* PNG (will only capture the current view)
* XML
* RAW (text file)
* ACTIONS (text file with only the types of actions to do)