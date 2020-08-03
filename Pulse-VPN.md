First, you need a Gridcard.

BCH does not officially support a Linux client for Pulse Secure VPN (Pulse).

The official Pulse client for Linux is buggy and clunky, and not easy to obtain. You can try getting it from

- Create an account on https://my.pulsesecure.net/
- [Arch User Repository](https://aur.archlinux.org/packages/pulse-secure/) (might need [icu64](https://aur.archlinux.org/packages/icu64/))
- [RPM from  l'Université de Nantes](https://wiki.univ-nantes.fr/_media/nomade:pulse_clients:ps-pulse-linux-9.1r5.0-b151-centos-rhel-64-bit-installer.rpm)
- [DEB and RPM from Isreal Institute of Technology](https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/ssl-vpn/install-pulse-client-linux/)

# OpenConnect

Openconnect is an open source CLI client available in your distro's repos. It's a bit clunky but it is reliable.

The version provided by Ubuntu's repos is out of date! v8.05-1 will **not** work with *vpn.childrens.harvard.edu*. Please upgrade to at least v8.10.

```
$ openconnect --version
OpenConnect version v8.10
Using GnuTLS 3.6.14. Features present: PKCS#11, RSA software token, HOTP software token, TOTP software token, Yubikey OATH, System keys, DTLS, ESP
Supported protocols: anyconnect (default), nc, gp, pulse
```

Attempt to log in:

```
sudo openconnect --protocol=pulse https://vpn.childrens.harvard.edu/
```

### Output

```
Connected to 134.174.21.41:443
SSL negotiation with vpn.childrens.harvard.edu
Connected to HTTPS on vpn.childrens.harvard.edu with ciphersuite (TLS1.2)-(RSA)-(AES-128-GCM)
Got HTTP response: HTTP/1.1 101 Switching Protocols
Enter user credentials:
Username:ch21XXXX
Password: <not shown>
Token code request:
Please enter your secondary token information:
```

Now it's asking you for a Gridcard response. To actually view the challenge you need to first make an invalid submission, e.g. <kbd>A</kbd> <kbd>Enter</kbd>

```
Failed authentication for user default/CH21XXXX. Invalid response to a challenge. Enter a response to the grid challenge [A1] [A4] [D5] [F5] using a card with serial number [REDACTED].
Please enter response:
```

Type the correct response.
Next you should see

```
Unexpected IF-T/TLS packet when expecting configuration.
Connected as 172.18.210.109, using SSL, with ESP in progress
ESP session established with server
```

You are now connected. The `openconnect` process will remain in the foreground.