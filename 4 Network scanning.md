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
