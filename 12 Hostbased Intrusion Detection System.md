# Hostbased Intrusion Detection System

# Samhain
The basics of the tool samhain are explained.

Samhain can be configure in the file `/etc/samhainrc`. In there you can configure the files/folders/binaries which should be monitored.

For initializing samhain the first time execute
```shell
# samhain -t init
```

Check for changes
```shell
# samhain -t check
```

Update the database. Interactive mode guides you through updating the db for every changed file/folder/binary.
```
# samhain -t update --interactive
```

# Debsums

MD5 checksums of installed packages can be verified with debsums.

# Snort

Run Snort
```shell
# snort -c /etc/snort/snort.conf -l /var/log/snort/
```
