# Passwords

## Password cracking with John the Ripper

[More information](http://www.openwall.com/john/) about John the Ripper, a cheat sheet can be found [here](https://countuponsecurity.files.wordpress.com/2015/06/jtr-cheat-sheet.pdf)

### Analyze password

John can give information about a password/password-hash stored in a file.
```shell
$ john {FILE}
```

### Benchmark system

For cracking passwords it is sometime good to know how powerful the current system is. John provides a basic benchmark test for this case. With the received information it is possible to calculate how long a brute force attack would take.
```shell
$ john --test
```

### Wordlist modus

To execute a dictionary attack with John, first create you wordlist (dictionary) and then pass it as an argument
```shell
$ john --wordlist={WORDLIST} {FILE}
```
