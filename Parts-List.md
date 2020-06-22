### Required Parts:
* Raspberry Pi 4B 2GB
* micro SD card 8GB+ 
* Power cable
* Speakers
* Laser module x2
* Sensor module x2

### Suggested Parts:
* Micro HDMI cable (for easier debugging and adding bluetooth)
* Perma-Prototyping hat (for cable management and preserving GPIOs for future projects)
* Raspberry Pi Case
* Heatsinks
* 3D printed sensor frame (makes alignment much easier)

### Notes:

For all the parts, ensure that **ALL DIGITAL OUTPUT IS 3V!!!** If you wire 5V into your pi, you risk destroying the pi.

The sensor module I went with is [here](https://www.amazon.com/gp/product/B00NLA4D4U/ref=ppx_yo_dt_b_asin_title_o07_s02?ie=UTF8&psc=1). This made setup and tuning very easy. To change the sensitivity all I needed to do was turn the potentiometer on top of the module. Thanks to the included output LED, I was able to easily determine if the sensors worked properly without writing a single line of code. This module works with 3V or 5V digital output depending on the supply voltage, so you can reuse it later in Arduino or other 5V projects.