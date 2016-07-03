# Rootkits

## Rootkit detection
Very basic list of possible ways to detects a rootkit on a system.
* Scan for suspicious hidden files, e. g. with `find /dir/to/scan -name ".*" -ls`
* Scan for files with nearly the same name as a 'normal' file
* List running processes with `# ps -ef`, and look after suspicious running processes
* Inspect suspicious binaries with `strace`
* Check with `debsums` if binaries got modified
* Monitor outgoing and incoming network traffic for suspicious behavior

## Rootkit aftermath
Basic steps to do after a rookit has been detected.
* make sure it is a rookit
* remove rootkit
* scan the infected system for damage
* restore the system to status before the infection (be careful to not reinstall the rootkit while restoring the system)
* identify other ,possible infected, systems and executed same the same steps as above
* investigate how the rootkit could get onto the system. Try to prevent future infections.

## Rootkit prevention
* Access logging
* Checksums (Samhain)
* Firewall
