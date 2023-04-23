## Building out Ubuntu

* [[Hardware Configuration|HardwareConfig]]
* Using server only: ubuntu-22.04.1-preinstalled-server-arm64+raspi.img
```
apt -y install net-tools openssh-server i2c-tools python3-rpi.gpio python3-smbus kate python3-pip locate
pip3 install adafruit-circuitpython-hts221 adafruit-circuitpython-ms8607 adafruit-circuitpython-htu31d adafruit-circuitpython-tsl2591 adafruit-blinka astropy hidapi psutil

ifconfig #note address
```

### Update system to latest os
```
apt update
apt -y full-upgrade
apt autoremove
apt autoclean
```

### Create swap file
```
swapon --show
fallocate -l 1G /root/swapfile
chmod 600 /root/swapfile 
mkswap /root/swapfile 
swapon /root/swapfile
vi /etc/fstab   # /root/swapfile swap swap defaults 0 0
swapon --show
top
```

### Update to full vim
```
apt-get update
apt-get install apt-file
apt-file update
apt-get install vim
```
* Options for .vimrc file
```
set number
set hlsearch
set incsearch
set ignorecase
set smartcase
set titlestring=%t
```

### Create sqm user
* Set password to 'allskysqm'
```
adduser sqm
```
* Modify /etc/group, add sqm to dialout group
* Also change root's password to the same

### Setup .bashrc for root and sqm
* [[.bashrc file|https://github.com/sifank/allskysqm/blob/main/bashrc]]

### Configure dhcp for wired 
* /etc/netplan/10-network-manager-all.yaml
```
# Let NetworkManager manage all devices on this system
network:
  version: 2
  renderer: NetworkManager
  ethernets:
          eth0:
            dhcp4: true
            dhcp6: true
            optional: true

```
* netplan generate
* netplan apply

### Disable RPI LEDs
 * Edit /boot/firmware/config.txt, add:
```
# Disable the PWR LED
dtparam=pwr_led_trigger=none
dtparam=pwr_led_activelow=off
# Disable the Activity LED
dtparam=act_led_trigger=none
dtparam=act_led_activelow=off
# Disable ethernet port LEDs
dtparam=eth_led0=4
dtparam=eth_led1=4
```
* reboot

### [[Setup WiFi HotSpot|WiFiHotspot]]

### [[Setup RTC|RTC]]

### [[Setup GPS|GPS]]

### [[Setup VNC|VNC]]

### [[Setup Env Sensors|EnvSensors]]

### Add to crontab (as root)
```# m h  dom mon dow   command

# Set the system clock to the RTC
@reboot /usr/sbin/hwclock --hctosys

# Every 2 min update stats for allsky image
*/2 * * * * /opt/KOBS/allskyscripts/allskyupdater > /opt/KOBS/allskyscripts/allsky.txt

# Every 2 min update info box info
*/2 * * * * /opt/KOBS/allskyscripts/infoboxupdater > /opt/KOBS/allskyscripts/infobox.html
```


