## Installing Aaron's indi-allsky

* [[Reference Aaron's indi-allsky WiKi|https://github.com/aaronwmorris/indi-allsky Following indi-allsky]]

```
# as root
chmod 777 /opt
# as user
cd /opt
git clone https://github.com/aaronwmorris/indi-allsky.git
cd indi-allsky
./misc/build_indi.sh
./setup.sh
```

### if you get this error:
```
The DBUS user session is not defined

Now that the dbus package has been installed...
Please reboot your system and re-run this script to continue
```
* then:
```
cd
systemctl --user enable indi-allsky.service
systemctl --user start indi-allsky.service
```

### sqlite performance (adding index)
```
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite 'CREATE INDEX idx_image_createDate_YmdH on image (CAST(STRFTIME("%Y", "createDate") AS INTEGER), CAST(STRFTIME("%m", "createDate") AS INTEGER), CAST(STRFTIME("%d", "createDate") AS INTEGER), CAST(STRFTIME("%H", "createDate") AS INTEGER));'
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite 'CREATE INDEX idx_video_dayDate_Ym on video (CAST(STRFTIME("%Y", "dayDate") AS INTEGER), CAST(STRFTIME("%m", "dayDate") AS INTEGER));'
```

### To run indi-allsky manually:
```
cd /opt/indi-allsky
source virtualenv/indi-allsky/bin/activate
./allsky.py run
```

### Add extra fields in info box (lower left corner of web pages)
* (I think this is covered elsewhere)
* (path to allskyupdater
* Add crontab entry to run this every 2 mins and output to /opt/KOBS/allskyscripts/infoboxupdater
```
# Every 2 min update info box info
*/2 * * * * /opt/KOBS/allskyscripts/infoboxupdater > /opt/KOBS/allskyscripts/infobox.html
```

