# Network configuration

## IP-addresses and netmasks

## Network interfaces

### List network interfaces

List all configured network interfaces:
```shell
# ifconfig
```
List all available interfaces:
```shell
# ip a
```

### Show ARP table
```shell
# arp -v
```

Alternatively display ARP cache with
```shell
# ip neighbor show
```
or
```shell
# apr -n
```

### Show routing table
```shell
# netstat -r
```

### Manually configure new network interface
Interfaces are configured in the interfaces configuration file under **/etc/network/interfaces**.

A sample file can found [here](../blob/master/2 Network configuration/interfaces)

#### Static configuration
For a static configuration add
```
auto eth0
iface eth0 inet static
    address 192.168.0.1
    netmask 255.255.255.0
    gateway 192.168.0.254
```
For ipv6, use
```
iface eth0 inet6 static
       address 2607:f0d0:2001:000a::0010
       netmask 64
       gateway 2607:f0d0:2001:000a::0001
```
To apply the changes restart networking
```shell
# /etc/init.d/networking restart
```




### Notes
* Before configuring an interface the routing table and ARP table are empty
