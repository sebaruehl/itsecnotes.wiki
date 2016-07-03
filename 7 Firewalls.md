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
TO DO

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

## Notes
