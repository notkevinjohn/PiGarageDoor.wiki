This is the code that actually runs on the Raspberry Pi to control the relay that opens and closes the door. We will use ssh to trigger this script from a remote device. This script will be saved in the home folder of the Raspberry Pi (/home/pi/).

![](https://github.com/notkevinjohn/PiGarageDoor/blob/master/Docs/Images/pythonCode.png?raw=true)

the first line is called a 'shebang' its a comment that tells the linux on our Pi that it should execute this script with python. Next we import a couple of libraries, the first one is the Rpi.GPIO library, which knows how to do things like turn pins on and off. We also import the time library which knows how to do things like wait for a predetermined time. 

After this, we specify that we will be controlling the device attached to pin 17. This is the pin to which we attach the input line of our relay. 
![](https://github.com/notkevinjohn/PiGarageDoor/blob/master/Docs/Images/pin17.png?raw=true)




