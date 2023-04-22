### Current issues:

* Both the indiserver and indi-allsky services were in 'failed' state at 5:43am (morning twilight)
* Need to turn off one LED on the rpi and cover the gps led
* Not sure what will happen with time in a different time zone from PST/PDT
    * I don't think the software will update the RTC, but GPS will get it right
    * I also don't think clicking the update time on the web page will update the RTC, but maybe this is ok

### Enhancements:
* Enhancement Eliminate the exposure time cap
* Enhancement Change text and background colors on UI to be more readable
* Enhancement Ability to set the exposure time (no auto adjust)

### Solved/Done:
* At twilight, gets out of memory and crashes
  * Reset the image scaling for FFMPEG to 50 and Image scale for timelapse to 70 
* After manual time set, allsky spins on camera BUSY: using an RTC now
* At dusk and dawn, kernel gets out of memory error and kills indi-allsky
  * Must enable time-lapse in config 
* IN RELEASE Bullet proof the gps routines
* Place sqm config fields at the top of the page: config broken out to several tabs
* Figure out how to do darks
* Add system io wait time to system status page
* Remove all other filesystem, only keep stats for / and /boot
* In Config, add field for observer and location names
* Add fields to fits header: lat, long, env temp, hum, dp, skytemp, pres, location, observer, # stars and jSQM value
* Fix web page 'delete all image' to actually delete all images (delete fits) !
* Add capability to download fits images from Image page
* Have webpage get gps info (lat, long and time) from GPS
* Add vnc server
* Does this always keep the gain set in config? Yes
* Set home page to public. Don't do this for our application
* How to set the offset? Use INDI-config, see below
* Superuser credentials got hosed. Need to figure out how to recoup or rebuild.
* If cam cooling pwr is not connected, setting the cam temp will crash allsky software
* Set cooling temp in the Config page, set cooling ramp in the Config page under INDI Config (bottom)
  * It will crash if your camera does not have cooling and you have it enabled. 
* Add summary (gps and # fits files) to infobox 