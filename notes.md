Once installed you can access the sqm via:
* Wifi Hotspot: allskysqm
* Web site: [​https://allskysqm.local](https://allskysqm.local/)
  * Public page: [​https://allskysqm.local/public](https://allskysqm.local/public) 
* Optionally you can ssh to connect: [​sqm@allskysqm.local](mailto:sqm@allskysqm.local)
  * Login: sqm/allskysqm 
* Optionally you can vnc: vncviewer allskysqm:1
  * Passwd: allskysqm
* Pages do not update/refresh right away, you may need to manually refresh the page
  * How to take darks
  * could take hours !
  * Cover lens, ideally in a dark room or area and also covered with dark material
    `systemctl --user stop indi-allsky
    cd /opt/indi-allsky
    source virtualenv/indi-allsky/bin/activate
    ./darks.py sigmaclip`

* According to manual and advice, gain s/b 121 and offset s/b 10