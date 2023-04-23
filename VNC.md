## Setting up a VNC server
* As root
```
apt -y install tightvncserver xfce4 xfce4-goodies
# answer passwd questions and 'n' to view only
vncserver -kill :1
```

* create service: /etc/systemd/system/vncserver@.service
```
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=sqm
Group=sqm
WorkingDirectory=/home/sqm

PIDFile=/home/sqm/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x800 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```
* To set the passwd (as user sqm):  vncpasswd 
  * Set to allskysqm

* then enable service
```
sudo systemctl daemon-reload
sudo systemctl enable vncserver@1.service
sudo systemctl start vncserver@1
sudo systemctl status vncserver@1
```

* reboot
