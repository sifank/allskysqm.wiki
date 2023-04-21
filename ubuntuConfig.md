## Building out Ubuntu



***

### Configure dhcp for wired 
* /etc/netplan/10-network-manager-all.yaml
```
# Let NetworkManager manage all devices on this system
network:
  version: 2
  #renderer: NetworkManager
  ethernets:
          eth0:
            dhcp4: true
            dhcp6: true
            optional: true

```
* netplan generate
* netplan apply

***
