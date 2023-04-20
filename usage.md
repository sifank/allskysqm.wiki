* Apply power and wait ~1 min for startup
*     Connect to WiFi hotspot:
*         allskysqm/allskysqm 
*     Connect to sqm web pages:
*         [​https://allskysqm/](https://allskysqm/) or [​https://allskysqm.local/](https://allskysqm.local/) or [​https://192.168.10.1/tps://allskysqm/](https://192.168.10.1/tps://allskysqm/) or [​https://allskysqm.local/](https://allskysqm.local/) or [​https://192.168.10.1/](https://192.168.10.1/)
*         Note: first time it will complain about the certificate, scroll down and answer yes to accept and probably yes again
*         Login: admin/allskysqm 
*     Wait for a current image on the 'Latest' page, refresh as needed
*     Enter location and observer on 'Config' page in the FITs fields
*     Verify settings
*         Exposure time: Latest Image page will show gain, ccd temp, time, lat/long and sensor data
*         Gain: Config page/Night Gain (121)
*         GPS: Config page/GPS Time Sync (off)
*             [InfoBox?](http://jadeseas:8128/koobs/wiki/InfoBox) (bottom left corner) will show current GPS status and current long/lat 
*         Offset: Config page/INDI Camera Configuration (Offset: 10)
*         Cooling: Config page/CCD Cooling, on/Target CCD Temp (-10) 
*     Purge all files (depending on use case)
*         Web/System/Utilities/Flush Images and Flush Timelapses 
*     Verify disk space
*         Web/System/Info 
*     Run for ~5 to 10 mins
*         Review images and adjust or reposition in field as necessary
*             Web/Latest 
*     Review images and select best
*         Web/Images, use the top bar to select and view images
*         Use the 'Fits' button on the bottom of this page to transfer an image
*             You can also use vnc or take out the sim and read it from a desktop, etc
*                 Images are located at: /var/www/html/allsky/images/ under a dated folder, then either a night or day folder, then a date_hour folder. They are time stamped. 
*     Shutdown via '[System/Utilities?](http://jadeseas:8128/koobs/wiki/System/Utilities)' web page
*         Wait 5 mins before removing power