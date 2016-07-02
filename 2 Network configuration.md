<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Network configuration](#network-configuration)
	- [IP-addresses and netmasks](#ip-addresses-and-netmasks)
	- [Network interfaces](#network-interfaces)
		- [List network interfaces](#list-network-interfaces)
- [ifconfig](#ifconfig)
- [ip a](#ip-a)
		- [ARP table](#arp-table)
- [arp -v](#arp-v)
- [ip neighbor show](#ip-neighbor-show)
- [apr -n](#apr-n)
- [ip neigh flush all](#ip-neigh-flush-all)
		- [Show routing table](#show-routing-table)
- [netstat -r](#netstat-r)
		- [Manually configure new network interface](#manually-configure-new-network-interface)
			- [Static configuration](#static-configuration)
- [/etc/init.d/networking restart](#etcinitdnetworking-restart)
			- [Configuring static routes](#configuring-static-routes)
- [ip route add {NETWORK} via {IP} dev {INTERFACE}](#ip-route-add-network-via-ip-dev-interface)
- [route add -net {NETWORK} netmask {NETMASK} gw {GATEWAY} dev {INTERFACE}](#route-add-net-network-netmask-netmask-gw-gateway-dev-interface)
- [ip route add default via {IP}](#ip-route-add-default-via-ip)
- [route add default gw {IP}](#route-add-default-gw-ip)
		- [Enable routing](#enable-routing)
		- [Notes](#notes)

<!-- /TOC -->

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

### ARP table
Show ARP table with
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

Delete ARP cache with
```shell
# ip neigh flush all
```

### Show routing table
```shell
# netstat -r
```

### Manually configure new network interface
Interfaces are configured in the interfaces configuration file under **/etc/network/interfaces**.

A sample file can found [here](../blob/master/2 Network configuration/interfaces).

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

#### Configuring static routes
Static routes can be added with
```shell
# ip route add {NETWORK} via {IP} dev {INTERFACE}
```
or with
```shell
# route add -net {NETWORK} netmask {NETMASK} gw {GATEWAY} dev {INTERFACE}
```
For default routes use
```shell
# ip route add default via {IP}
```
or
```shell
# route add default gw {IP}
```
This will only add the routes to routing table, the changes will be lost after reboot. For persistence add the configurations to the **interfaces** file.
```
up route add -net 192.168.1.0 netmask 255.255.255.0 gw 192.168.1.1
down route del -net 192.168.1.0 netmask 255.255.255.0 gw 192.168.1.1
up route add default gw 192.168.1.1
down route del default gw 192.168.1.1

```
And for ipv6 add
```
up ip -6 route add 2607:f0d0:2001:000b::0010/64 via 2607:f0d0:2001:000b::0001
down ip -6 route del 2607:f0d0:2001:000b::0010/64 via 2607:f0d0:2001:000b::0001
up ip -6 route add default via 2607:f0d0:2001:000b::0001
down ip -6 route del default via 2607:f0d0:2001:000b::0001
```

### Enable routing
To enable ipv4 routing on a system, uncomment or add **net.ipv4.ip_forward=1** in **/etc/sysctl.conf**

### Notes
* Before configuring an interface the routing table and ARP table are empty
* After configuring a new interface the configuration is visible in the routing table
* Static routes can also be seen in the routing table
