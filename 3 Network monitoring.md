# Network monitoring

## TCP Dump
Generate TCP traffic.
```shell
netcat <ip> 22
```

Monitor TCP traffic
```shell
tcpdump -n -tttt -i eth1 tcp
```
 Monitor ftp traffic
 ```shell
 tcpdump -A port ftp -v
 ```

## Notes
* TCP connections
 1. SYN -> SYN/ACK -> ACK
 2. DATA -> DATA/ACK -> ACK -> ACK
 3. FIN -> FIN/ACK -> ACK
