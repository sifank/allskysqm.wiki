## Setting up a WiFi Hotspot

* For a headless (ssh) rpi, use the manual cmd nmcli
```
nmcli d wifi hotspot ifname wlan0 ssid sqm password allskysqm
```

* Modify /etc/NetworkManager/system-connections/Hotspot.nmconnection
  * Set: autoconnect=true
* Also check SSID (allskysqm) and psk (allskysqm)
