# Network scanning

## NMAP

### Basic scanning
```shell
$ nmap {IP}
```

Fingerprint scan (OS Detection)
```shell
$ nmap -O {IP}
```

Scan specific port range
```shell
$ nmap -p 20-100 {IP}
```

FIN scan
```shell
$ nmap -sF {IP}
```


## Notes

* It it also possible to do a fingerprint scann with `nmap -A`, but by doing this namp also tries to login on the scanned system. That can lead to an entry in `/var/log/auth.log`. If you want to stay anonymous you should not use this option.
* Scanning ipv6 networks is often not practicable because of huge number of hosts. Instead send a multicast over the global address (e.g. `ping6 ff02::1`). The hosts which answer the ping are up and can be scanned with nmap.
* Scanning local networks uses the ARP protocol, for non local networks the IP protocol is used. Because of ARP in local networks, MAC addresses are also resolved.
* By default does Nmap a SYN-scan for ipv4 (establishing only half of a connection), for ipv6 it does a connect scan (establishing a full connection).
* By default Nmap scans for every protocol the 1000 most used ports.
* A FIN-scan sets instead of the SYN-flag a FIN-flag. If a scanned system follows RFC guide lines it responses with a RST if a port is open and with no answer if the port is closed.
