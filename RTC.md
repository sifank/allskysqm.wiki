## Setting up the RTC (I2C PCF8523)

* Verify i2c device 0x68 exists
```
i2cdetect -y 1
```

* Verify pcf8523 module exists, then add to dtoverlay devices
```
sudo modprobe rtc-pcf8523
sudo echo pcf8523 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
```

* Verify i2c device 0x68 is now set to 'UU'
```
i2cdetect -y 1
```

* Test and set the RTC
```
hwclock -r or hwclock --show #see what it's currently set to
hwclock --set --date="2023-04-15 23:23:00" # manually set it
# or
hwclock systohc  # set the hardware clock to the system time
```

* Repeat the read to verify it's set

* vi /lib/udev/hwclock-set  set it to the following:
```
#!/bin/sh
# Reset the System Clock to UTC if the hardware clock from which it
# was copied by the kernel was in localtime.

dev=$1

# if [ -e /run/systemd/system ] ; then
#    exit 0
# fi

if [ -e /run/udev/hwclock-set ]; then
    exit 0
fi

if [ -f /etc/default/rcS ] ; then
    . /etc/default/rcS
fi

# These defaults are user-overridable in /etc/default/hwclock
BADYEAR=no
HWCLOCKACCESS=yes
HWCLOCKPARS=
HCTOSYS_DEVICE=rtc0
if [ -f /etc/default/hwclock ] ; then
    . /etc/default/hwclock
fi

if [ yes = "$BADYEAR" ] ; then
    # /sbin/hwclock --rtc=$dev --systz --badyear
    /sbin/hwclock --rtc=$dev --hctosys --badyear
else
    # /sbin/hwclock --rtc=$dev --systz
    /sbin/hwclock --rtc=$dev --hctosys
fi
```

* Add to /boot/firmware/config.txt
```
# for 8523 rtc
dtoverlay=i2c-rtc,pcf8523,addr=0x68
```

* Reboot and check the time with hwclock --show
* If this works then add to root's crontab:
```
# Set the system clock to the RTC
@reboot /usr/sbin/hwclock --hctosys
```

* To remove new_device:
```
cat /dev/null > /sys/class/i2c-adapter/i2c-1/new_device
( ?? cat /dev/null > ./devices/platform/soc/fe804000.i2c/i2c-1/new_device)
```