## NOTES:
* [Aaron's indi-allsky WiKi](https://github.com/aaronwmorris/indi-allsky/wiki)
### Access:
  * Wifi Hotspot: 
    * SSID: sqm
    * Password: allskysqm
  * Web site: 
    * Public page: [​https://allskysqm.local/public](https://allskysqm.local/public) 
    * Management: [​https://allskysqm.local](https://allskysqm.local/)
      * Auth:  sqm/allskysqm
  * SSH: 
    * ​sqm@allskysqm.local
    * Login: sqm/allskysqm 
  * VNC: 
    * vncviewer allskysqm.local:1
    * or vncviewer 10.42.0.1:1
    * Passwd: allskysqm

### Bulk download
* Images are located on the sim card under:
  * /var/www/html/allsky/images/[ccdxxxx]/[date]/[day or night]/[hr_min]/[ccdxxxxx.fits or .png]

### How to take darks
  * could take hours !
  * Cover lens, ideally in a dark room or area and also covered with dark material
```
systemctl --user stop indi-allsky
cd /opt/indi-allsky
source virtualenv/indi-allsky/bin/activate
./darks.py sigmaclip
```

### Misc
* Pages do not update/refresh right away, you may need to manually refresh the page
* According to manual and advice, gain s/b 121 and offset s/b 10