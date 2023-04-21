##  System tuning
* Journal to mem instead of disk (esp on a simm, reduces ware)
  * vi /etc/systemd/journald.conf.d/25-volatile.conf
```
[Journal]
Storage=volatile
Compress=yes
RateLimitIntervalSec=30s
RateLimitBurst=10000
SystemMaxUse=20M
```
* Delay writes (accumulates and writes less often) and put /tmp in memory
  * vi /etc/fstab (add commit=300 to /)
```
LABEL=writable  /       ext4    discard,errors=remount-ro,commit=300    0 1
```

* Decrease swappiness
  * vi /etc/sysctl.d/90-swappiness.conf
```
vm.swappiness = 1
```
* sysctl --system