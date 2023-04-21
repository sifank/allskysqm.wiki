* As the owning user:
```
cd /opt/indi-allsky
git pull origin master
   # if issues
   # git fetch --all
   # git reset --hard origin/master
systemctl --user stop indi-allsky
systemctl --user stop gunicorn-indi-allsky.socket
./setup.sh
    #If you get a message about repositories not being valid, you may have to re-enable NTP time sync
    #  sudo timedatectl set-ntp true
    # it might also tell you to reboot and rerun setup.sh
systemctl --user start indi-allsky
    # or better yet, reboot
```
 * Update VERSION file (/opt/KOBS/allskyscripts/setVersion)
 * Rebrand (/opt/KOBS/allskyscripts/Rebrand)
 * Then apply the mods
   * /opt/KOBS/allskyscripts/Rebrand
   * /opt/KOBS/allskyscripts/setVersion
   * /opt/KOBS/allskyscripts/addFITShdr
