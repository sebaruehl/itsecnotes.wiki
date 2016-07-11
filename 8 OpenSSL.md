# OpenSSL

The following chapters contain the information needed to create the certificates singing authority and an how you can create and sign an new certificate with it:

All the provided configuration files take fields form the full sample file from `/etc/ssl/openssl.cnf`.

## Create new CA certificate

A openssl configuration file for creating an new CA certificate containing only basic configuration can be found [here](../blob/master/OpenSSL/openssl-ca_basic.conf).


# Steps
```shell
$ openssl genrsa -aes128 -out fd.key 2048
$ openssl req -new -key fd.key -out fd.csr
$ openssl req -text -in fd.csr -noout
$ openssl x509 -x509toreq -in fd.crt -out fd.csr -signkey fd.key
$ openssl x509 -req -days 365 -in fd.csr -signkey fd.key -out fd.crt
$ openssl req -new -x509 -days 365 -key fd.key -out fd.crt
$ openssl x509 -text -in fd.crt -noout
```

# TLS

The TLS Handshake Protocol involves the following steps:

-  Exchange hello messages to agree on algorithms, exchange random
   values, and check for session resumption.
-  Exchange the necessary cryptographic parameters to allow the
   client and server to agree on a premaster secret.
-  Exchange certificates and cryptographic information to allow the
   client and server to authenticate themselves.
-  Generate a master secret from the premaster secret and exchanged
   random values.
-  Provide security parameters to the record layer.
-  Allow the client and server to verify that their peer has
   calculated the same security parameters and that the handshake
   occurred without tampering by an attacker.
