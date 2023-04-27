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

### Rebranding (URL pages to 'SQM')
* Create/add the Rebrand script to /opt/KOBS/allskyscripts/
 * [[addFITShdr script|https://github.com/sifank/allskysqm/blob/main/Rebrand]]


### Add environmental metadata to FITS headers

* Look for this in /opt/indi-allsky/indi_allsky/image.py
```
if not v:
                 # skipping empty values
                 continue

             hdulist[0].header[k] = v
                                               
                                         # <----- you will insert here

         #logger.info('Final HDU Header = %s', pformat(hdulist[0].header))
 
         filename_p.unlink()  # no longer need the original file

```
* And insert this:
```
        ### ADDED by KOBS/Sifan --------------------------\
        hdulist[0].header['COMMENT'] = "The following are added from the allsky SQM"
        with open('/opt/KOBS/allskyscripts/allsky.txt') as allskyData:
            for line in allskyData:
                data = line.rstrip().split(":")
                match data[0]:
                    case "UTC time":
                        hdulist[0].header['GPSTIME'] = "%s:%s:%s" % (data[1].lstrip(), data[2].lstrip(), data[3].lstrip())

                    case "Skytemp":
                        hdulist[0].header['SKYTEMP'] = data[1].lstrip()
                    case "Temp":
                        hdulist[0].header['ENVTEMP'] = data[1].lstrip()
                    case "Hum":
                        hdulist[0].header['ENVHUM'] = data[1].lstrip()
                    case "DP":
                        hdulist[0].header['ENVDEW'] = data[1].lstrip()
                    case "Pres":
                        hdulist[0].header['ENVPRES'] = data[1].lstrip()
 
        hdulist[0].header['SQM'] = "" 
        #-------------------------------------------------
```
* Be careful of formating:
  * Indents should all be spaces
  * The '#-----' lines should line up '# Logger' line below it

* There is a script to do this but it has issues (that last release changed things...)
 * [[addFITShdr script|https://github.com/sifank/allskysqm/blob/main/addFITShdr]]

### [[Note the 'Pull Request #' from Aaron's WiKi code page|https://github.com/aaronwmorris/indi-allsky]]
  * Replace 'xx' with that number:
```
echo -n "PR: xx" > /opt/indi-allsky/VERSION
```

