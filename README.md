# Networking-Protocols-Cheatsheet
Quick-reference cheatsheet for common networking protocols, ports, and enumeration commands (compiled from TryHackMe labs and CTF practice).


## Ports at a glance

| Protocol | Port | Transport | What it does | 
| --- | --- | --- | --- |
| DNS | 53 | UDP (TCP for large replies) | Turns domain names into IP's |
| HTTP | 80 | TCP | Communicates with web server |
| FTP | 21 | TCP | Transfer files | 
| SMTP | 25 | TCP | Defines how a mail client talks with a mail server |
| WHOIS | 43 | TCP | Looks up who registered a domain |
| HTTPS | 443 | TCP | Encrypted HTTP (HTTP over TLS) |
| POP3 | 110 | TCP | Downloads email to one device |
| IMAP | 143 | TCP | Syncs email across devices, keeps it on the server |

## DNS 
Domain Name System (DNS) translates domain names (like google.com) to an IP address so your device can connect to servers on the internet.  




