## AllSky SQM Hardware Configuration

* Raspberry Pi 4, 4GB
  * Samsung EVO Plus MicroSD - 128 GB
* Fan hat or POE fan hat
* [[Adafruit Ultimate GPS hat|https://www.adafruit.com/product/2324]]
  * [[Stacking header|https://www.adafruit.com/product/2223]]
  * [[SMA to uFL Adapter cable (for antenna)|https://www.adafruit.com/product/851]]
  * [[External Active Antenna|https://www.adafruit.com/product/960]]
* ZWO ASI294mc-pro
* [[T2 to M4/3 adapter (Meike fisheye to ZWO)|https://www.365astronomy.com/zwo-t2-to-m4-3-micro-four-thirds-lens-adapter-to-attach-olympus-panasonic-etc-lens-to-zwo-asi1600-camera?search=ZWO%20T2%20to%20M4%2F3%20adapter]]
* [[Meike 3.5mm fisheye lens|https://www.bhphotovideo.com/c/product/1584831-REG/meike_mk_3_5mm_f2_8_mft_3_5mm_f_2_8_ultra_wide.html]]
* Powerwerx 10-32VDC to USB 5VDC Power (Buck) Converter (to USB-C right angle)
* USB C to USB Short Connector, 0.5 ft, 2-pk (RPI to Camera)
* 2 * CR1220 batteries (for GPS and RTC)
* 12V 5A AC power adapter and/or 12v Li battery for UPS, 5 Ah
  * Female 2.5mm 12V connector for buck converter to Y splitter cable
* 12V 'Y' splitter cable (f to 2* M), splits incoming pwr to camera and buck converter for RPI
* [[Extra high Raspberry Pi4 case|https://www.adafruit.com/product/5040]]


* I2C chain
  * [[SparkFun Qwiic I2C shim (solders ontop Ultimate GPS and provides I2C bus)|https://www.sparkfun.com/products/15794]]
  * [[Stemma cables (for I2C devices), 3 * 50mm and 2 * 200mm|https://www.adafruit.com/product/4399]]
    * One of the 200mm cables will have one end cut off and attached to the IR temp sensor
  * LTC4311 I2C Terminator/Repower
  * PFC8523 Real Time Clock (RTC)
  * MS8607 Temp/Hum/Dp/Pressure for internal env sensor
  * HTU31D Temp/Hum/Dp for external evn sensor
  * [[MLX90614 IR Temp sensor (cloud cover)|https://www.amazon.com/MLX90614ESF-Non-Contact-Infrared-Temperature-Arduino/dp/B07YZVDWWB/ref=asc_df_B07YZVDWWB/?tag=hyprod-20&linkCode=df0&hvadid=459719509802&hvpos=&hvnetw=g&hvrand=16148015487993389841&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9033002&hvtargid=pla-938620336480&psc=1]]
