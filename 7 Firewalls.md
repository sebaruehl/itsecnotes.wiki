# Firewalls

## Basics

There are different possible application to configure a firewall. The most basic one is `iptables`.

### Comparison `iptables` to `ferm`
TO DO

### Display configured rules
The configures packet rules and policy rules can be shown with
```shell
# iptables -L -n -v
```

### Chains
You can declare rules for three different chains.
* INPUT: for incoming traffic
* FORWARD: for forwarded packets
* OUTPUT: for outgoing traffic

### Actions
There are different actions for how to handle an specific packet.
* ACCEPT: accept the packet
* DROP: drop the packet
* LOG: log the connection

### States
There are different states a packet can be in.
* ESTABLISHED: packet is part of an established connection
* RELATED: packets related to an established connection
* INVALID: packets is corrupted/invalid

### Configure policies
Policies can be set with
```shell
# iptables -P {CHAIN} {ACTION}
```
On way to setup a firewall is to drop all traffic by default and allow the wanted packets with different rules. This can be accomplished with setting to policies to drop everything for each chain.
```shell
iptables -P INPUT   DROP
iptables -P OUTPUT  DROP
iptables -P FORWARD DROP
```
### Delete rules

Following commands delete all possible configured rules and policies.
```shell
# iptables -F
# iptables -X
# iptables -Z
# iptables -t nat -F
```

## Static packet firewall

A sample bash script for configuring a static packet firewall can be found [here](../blob/master/7 Firewalls/static_firewall). In this example following rules are configured:
* Delete all rules/policies
* Drop all traffic by default
* Allow incoming and outgoing ssh with logging
* Allow incoming and outgoing ftp

## Dynamic packet firewall

A sample for the dynamic version of the above static firewall can be found [here](../blob/master/7 Firewalls/dynamic_firewall). It has the same rules configured.

## Start firewall at system start
A firewall should be present at system start, furthermore it should be running before the network interfaces are up to prevent possible malicious traffic. This can be accomplished with `iptables-save` and a bash script which is executed before the network configuration file is loaded.

Save iptables configuration which should be restored at system start.
```shell
# iptables-save > /etc/iptables.up.rules
```
Create a bash script in '/etc/network/if-pre-up.d/' and make it executable.
```shell
# touch /etc/network/if-pre-up.d/iptables
# chmod +x /etc/network/if-pre-up.d/iptables
```
A sample script can be found [here](../blob/master/7 Firewalls/iptables).

## Anti spoofing configuration
To protected a system against spoofing attacks you have to block all internal ip addresses which come from the outside and only allow ip addresses coming from the internal network in the internal network.

A sample configuration can be found [here](../blob/master/7 Firewalls/anti_spoofing). The sample system here uses the interface `eth2` for connecting to the outside and `eht1` for its own subnet. There are samples for both ipv4 and ipv6.

## NAT/PAT
A sample file can be found [here](../blob/master/7 Firewalls/NAT)

## Connection-Tracking-Table
Show content of the connection-tracking-table.
```shell
# cat /proc/net/ip_conntrack
```
To get the fill level just count the lines of the table.
```shell
# wc -l /proc/net/ip_conntrack
```
Get the maximum fill level.
```shell
# sysctl net.ipv4.netfilter.ip_conntrack_max
```
## Notes
* NAT automatically loads the connection-tracking-module and all connections will be kept in storage. This is not always desired. As a solution, connections which are not coming from or going to the target of the NAT can be excluded from the connection tracking with NOTRACK.
