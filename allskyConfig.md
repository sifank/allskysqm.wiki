## Configuration for indi-allsky sqm

### Web/Config/Image FFMPEG Frame Rate
* Set to 25

### Web/Config/Image FFMPEG Scaling
* Set to 75

### Web/Config/Image 
* Image file type: PNG

### Web/Config/Image Extra Image Text File
* Set to: /opt/KOBS/allskyscripts/allsky.txt

### Web/Config/Admin Extra Image HTML File (for InfoBox)
* Set to: /opt/KOBS/allskyscripts/infobox.html

### Web/Config/Image Image expire/Timelapse 
* Set expire according to how large your sim card is 
  * 32gb ~ 4 days

### Web/Config/Camera/Image FITS headers
* Turn on save FITS files
* Fill out the headers fields
  * INSTRUME
  * OBSERVER
  * SITE
  * OBJECT
  * NOTES
* Note, these field names can be changed as well

### Web/Config/Camera/Image Image Labels
* Turn on
```
{timestamp:%Y%m%d %H:%M:%S}
Exposure {exposure:0.6f}
Gain {gain:d}
Temp {temp:0.1f}{temp_unit:s}
Stars {stars:d}\nSQM {sqm:0.0f}
SQM {sqm:0.0f}
Moon Alt {moon_alt:0.1f}
Moon Phase {moon_phase:0.1f}%
```
### Web/Config/Camera/Image/Fonts
* For ASI294mc-pro
```
OpenCV Font:    Sans-Serif
Font Scale:     1.5
Font Thickness: 4

Text Height:    60
Text X Offset:  10
Text Y Offset:  40
Text Color:     200,200,200
Font Outline:   turned on
```
* For ASI120mc
```
FONT:           Sans-Serif
FONT_HEIGHT:    20
FONT_X:         5
FONT_Y:         20
FONT_COLOR:     230,230,230
FONT_SCALE:     .5
FONT_THICKNESS: 2
FONT_OUTLINE:   true
DATE_FORMAT:    %Y%m%d %H:%M:%S
```

### Web/Config/Camera Cooling (for ASI294)
```
CCD Cooling:    turn on
Target CCD Temp:-15
```

### Web/Config/Camera INDI Camera Config
* For ASI294mc-pro
```
{
    "PROPERTIES": {
        "CCD_CONTROLS": {
            "BandWidth": 40,
            "Offset" : 10
        },
        "CCD_TEMP_RAMP": {
            "RAMP_SLOPE": 5,
            "RAMP_THRESHOLD": 0.5
        }
    }
}
```
* For ASI120mc
```
{
    "PROPERTIES": {
        "CCD_CONTROLS": {
            "BandWidth": 40,
            "Offset" : 10
        }
    },
    "SWITCHES": {
        "CCD_VIDEO_FORMAT": {
            "on": [
                "ASI_IMG_RAW16"
            ],
            "off": [
                "ASI_IMG_RAW8"
            ]
        }
    }
}
```

### Web/Config/Camera/CCD Cooling
* Turn on
* Set to -10

### Web/Config/Admin
* Enable GPS Time Sync

### Web/Config/Admin 
* Extra HTML Info File:  /opt/KOBS/allskyscripts/infobox.html

### Set or change the privileged web user
```
# As user (sqm)
cd /opt/indi-allsky
source virtualenv/indi-allsky/bin/activate

#New Users
./misc/usertool.py adduser -u sqm

#Change password (set to allskysqm)
./misc/usertool.py resetpass -u sqm

#Set user as administrator
./misc/usertool.py setadmin -u sqm
```