### Required Parts:
* Raspberry Pi 4B 2GB - [amazon](https://www.amazon.com/Raspberry-Model-2019-Quad-Bluetooth/dp/B07TD42S27/ref=sxts_sxwds-bia-wc-p13n1_0?cv_ct_cx=Raspberry+pi&dchild=1&keywords=Raspberry+pi&pd_rd_i=B07TD42S27&pd_rd_r=2d8fc68e-5347-4e96-a93d-2d7d0eae2a58&pd_rd_w=ICcfF&pd_rd_wg=K7bX5&pf_rd_p=1da5beeb-8f71-435c-b5c5-3279a6171294&pf_rd_r=53RYDHC4X22EGEBNQFNW&psc=1&qid=1592858394&sr=1-1-70f7c15d-07d8-466a-b325-4be35d7258cc)
* micro SD card 8GB+ - The OS and programs take up about 7.5GB so if you need lots of sounds, get a bigger card.  
* Power cable - [amazon](https://www.amazon.com/Waveshare-Official-Raspberry-100-240V-Voltage/dp/B07W93C4Z9/ref=sr_1_1?crid=2TTJRKXYZDHXM&dchild=1&keywords=pi+4b+power+supply&qid=1592858000&s=office-products&sprefix=pi+4b+power+%2Coffice-products%2C239&sr=1-1-catcorr)
* Speakers
* Laser module x2 - [amazon](https://www.amazon.com/gp/product/B01I1J12JO/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* Sensor module x2 - [amazon](https://www.amazon.com/gp/product/B00NLA4D4U/ref=ppx_yo_dt_b_asin_title_o07_s02?ie=UTF8&psc=1)

### Suggested Parts:
* Micro HDMI cable (for easier debugging and adding bluetooth)
* Perma-Prototyping hat (for cable management and preserving GPIOs for future projects)
* Raspberry Pi Case
* Heatsinks
* 3D printed sensor frame (makes alignment much easier)
* Extension cord / power strip

### Notes:

For all the parts, ensure that **ALL DIGITAL OUTPUT IS 3V!!!** If you wire 5V into your pi, you risk destroying the pi.

The sensor module I went with is [here](https://www.amazon.com/gp/product/B00NLA4D4U/ref=ppx_yo_dt_b_asin_title_o07_s02?ie=UTF8&psc=1). This made setup and tuning very easy. To change the sensitivity all I needed to do was turn the potentiometer on top of the module. Thanks to the included output LED, I was able to easily determine if the sensors worked properly without writing a single line of code. This module works with 3V or 5V digital output depending on the supply voltage, so you can reuse it later in Arduino or other 5V projects.