## Building out Ubuntu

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
* [.bashrc file](https://github.com/sifank/allskysqm/blob/main/bashrc)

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

### [[Setup WiFi HotSpot|WiFiHotspot]]

### [[Setup RTC|RTC]]

### [[Setup GPS|GPS]]

### [[Setup Env Sensors|EnvSensors]]


