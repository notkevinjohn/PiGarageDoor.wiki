Lets start by understanding how a garage door works. Usually you have some kind of momentary switch you press to trigger the door. When you press this button, the garage door opener gets a signal that tells it to open or close. It does this by completing the circuit, and allowing current to flow between the positive and negative terminals. 
![](https://github.com/notkevinjohn/PiGarageDoor/blob/master/Docs/Images/GarageDoorCircuit.png?raw=true)

In this project, we want to be able to have a second way of controlling the garage door (we don't want to lose the ability to open and close it from the switch). You could imagine adding a second switch, just like the first, by wiring it in parallel with the first. If either of these two switches are pressed, a complete circuit is present and the garage door will open or close. 
![](https://github.com/notkevinjohn/PiGarageDoor/blob/master/Docs/Images/GarageDoorCircuit2.png?raw=true)

Of course, that's not what we're really going to do, we are really going to insert an embedded device in place of a switch. It will be able to accomplish the same function, but instead of controlling it with a finger press, we control it with code. 
![](https://github.com/notkevinjohn/PiGarageDoor/blob/master/Docs/Images/GarageDoorCircuit3.png?raw=true)

If you follow the wires from your button to the garage door opening, you'll find something like the image you see here. If you measure the potential between the two wires, you should see some voltage. You may see other wires that connect to things like the trip sensors near the door, but we'll be ignoring those. 