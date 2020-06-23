### Potential problems

##### Lasers didn't turn on - 
*Possible Causes:*
* daemons not started - In the command line, run `systemctl list-unit-files`. Scroll through this output and check the states of "ballotboxpi.service", "USB_mounted.path", and "reload_bbp.service". Each of these should be shown as "enabled". If they are not enabled, run `sudo systemctl enable unitnamehere` for each disabled unit. If that doesn't work, run `sudo systemctl restart unitnamehere` and finally `sudo systemctl daemon-reload` followed by `sudo reboot`.
* low power / failed boot - Check the green LED next to the red power LED on the pi. If it is blinking in a repeatable pattern, google that to figure out what boot error that corresponds with. Most likely it is simply a low power issue and the power source is poor or the power supply has gone bad.
* micro SD failure - Carefully remove the micro SD from the pi and insert it into your computer. See if the computer recognizes it as a device. If it does it could just be corrupted. If not, the micro SD likely needs to be replaced. To set up a new micro SD or repair a corrupted one either follow the steps in the [build guide](https://github.com/spacemuggle/BallotBoxPi/wiki/Build-Guide#flashing-the-os-onto-micro-sd) or flash the supplied backup .IMG file using [balenaEtcher](https://www.balena.io/etcher/).

##### Neither the Lasers or the sensors turned on (no lights anywhere) -
*Possible Causes:*
* no power - First make sure the pi has power by checking the red LED on the pi itself. If it is off, try another outlet.
* loose pihat - Make sure the permaproto board is firmly attached to the pi and not touching any bare metal
* broken sensors - If the pi shows it has power but nothing is lighting up, it could possibly be a failed boot and a hardware failure of the sensor. If this is the case, simply replace the sensors with a new one and re [calibrate](https://github.com/spacemuggle/BallotBoxPi/wiki/Build-Guide#calibrating-the-sensors). Just make sure the pi is still functional before going through that process.
* fried pi - Chances are if there are no signs of life and you have checked everything else, the pi is dead. You can try plugging it into a monitor or SSH in to see if the pi is operating. For SSH help, lookup headless pi setup.

##### Everything turns on, but no sound is coming out
*Possible Causes*
* bad speaker connection - Make sure the aux cord is securely plugged into the pi. Next try checking another cord and another speaker.
* sensor misaligned - Look at the laser and make sure the beam is contacting the sensor squarely.
* sensor miscalibrated - There are two green LEDs on each sensor. When the laser is hitting the sensor properly and the sensor is working, only 1 LED is lit. When the beam is interrupted both LEDs are lit. If the state of LEDs is not changing when the beam is interrupted, you need to re [calibrate](https://github.com/spacemuggle/BallotBoxPi/wiki/Build-Guide#calibrating-the-sensors) the sensor.

##### Other / Unexpected behavior
For more detailed information, run the program directly from the command line using `python3 /home/pi/Coding/Projects/BallotBoxPi/ballotboxpi.py` or the full path of wherever you stored the program. You should see some helpful print statements that might point you in the right direction. There should also be a bbp_run.log file generated each time the program starts that you can look through for more information.