## Flashing the OS onto micro SD

This build used the latest (as of 6/20/2020) [Raspberry Pi OS image](https://www.raspberrypi.org/downloads/raspberry-pi-os/). Follow the directions there to flash to a micro SD card. You will need at least 8GB but 16GB is recommended and not much more expensive.

## Building the sensor array

The first step of building the array is to print the frame. This can be found [here](https://www.thingiverse.com/thing:4444818). After printing the frame, clean up any imperfections and dry fit your components. Once you are happy with the orientation you can affix each component with a few dabs of hot glue.

Once the frame is printed, determine how long you will need your wires to be. Add 6 in to that and cut the wires. You will need a total of 10 wires. Color coding them will make everything much easier. For this manual I will use the color code below:

**_RED_ - Power**  
**_BLACK_ - Ground**  
**_BLUE_ - Data**  

_**INSERT FRITZING DIAGRAM HERE**_

The diagram above shows the basic connections needed to make this project. I used a breadboard for ease and clarity but I suggest transferring this design to a permaproto board designed for the pi.

**NEVER MESS WITH THE PINS WHILE THE PI IS ON.** You risk shorting out your pi and ruining it.

The GPIO pins I used for the sensor array are pins [1, 5, 7, 9, 11, & 13]. Pins [5, 7, 11, & 13] could be any input-output pin on the pi. Pins [5, 7] will take input from the light sensors and pins [11, 13] will power our lasers. Pin [1] will power both sensors with 3.3V. Pin [9] will be a common ground pin for all components.

Since your lasers and sensors may be different, check the wiring before soldering. Temporarily connect a jumper cable to the 3.3V output on pin 1 and another jumper cable to ground on pin 9. Then try a few different configurations to determine your power and ground on each component. Write this down so you can remember later.

Now we need to route the wires through the frame. Create a 3 wire bundle (_Red, Black, & Blue_) for each sensor, and a 2 wire bundle (_Red & Black_) for each laser. I twisted these together to help them stay together. Now feed each bundle through the hole on the frame under where each component attaches. The sensors are the larger side. Once all the wires are routed we can move on to soldering.

For each sensor, solder _Red_ to voltage in pin, _Black_ to the ground pin, and _Blue_ to the center data pin. For each laser, solder _Red_ to voltage in, _Black_ to ground, and ignore the center pin. Once you are sure there is no bridging between pins snip the excess from each pin.

Now you can connect the wires to your breadboard, perma-proto board, or directly to your pi. 

##### Sensor Wiring:
For each sensor, connect _Red_ to pin 1 and _Black to pin 9. Now connect one sensor's _Blue_ data cable to pin 5, and the other sensor's _Blue_ data cable to pin 7.

##### Laser Wiring:
For one laser, connect _Red_ to pin 11, and for the other laser connect _Red_ to pin 13. Connect both _Black_ wires to ground pin 9.

### Calibrating the sensors:
If you did the wiring correctly, when you turn on the pi either one or two LED's on the sensor should light up. One of these lights indicates power and should always be on. The other light indicates the state of detection. On means it is detecting light, off means it is not. You want to make sure that it does not detect light when the lasers are off. 

Before calibration, make sure the lasers are off and you are in an area without too much ambient light. To adjust the sensitivity, turn the screw located on top of the sensor just past where they turn off. Once the code is installed you can easily readjust this if they do not detect the laser light.

## Cloning the git repository

Connect to your raspberry pi either through SSH or with a monitor and keyboard. Find a folder where you want to store the code and clone the repository using the command line code below. I used "/home/pi/Coding/Projects" as my folder.

`cd /home/pi/Coding/Projects` then `git clone https://github.com/spacemuggle/BallotBoxPi.git`

If you use a different directory than I did you will need to edit the `Main_dir` variable at the top of the file.
Now you can manually run the code with `python3 ballotboxpi.py` to make sure everything is working properly.

## Setting up auto-run

