### Cleanup steps before releasing to public

* Modify /opt/KOBS/envStatus
  * remove lux function and print
  * remove '-l' and one line summary print 
* Remove /root and /home/sqm .ssh files
* Trim /etc/hosts back to only required
* Reset network to dhcp for wired connection
  * Modify /etc/netplan
    * Remove 10* and 20*
    * Move ~save/01* . 
* Rename to allskysqm
* Change passwords for root, sqm to allskysqm
* Change password for admin for web to allskysqm
  * (place cmds here) 
* Change vnc password to allskysqm (vncpasswd)
* Reset config for INDI CONFIG (for camera and fonts)
* Copy in from /opt/KOBS/sqm: envStatus, startGPSD
* Remove lux info from envStatus and allskyupdater
* Remove dynSysInfo and staticSysInfo from /opt/KOBS and from crontab
* Remove user sifan's info (.ssh esp), change password, groups, etc