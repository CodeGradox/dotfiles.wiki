# Troubleshooting

## Wireguard and network is down after suspend

If Wireguard has been setup via NetworkManager, then you may have experienced an issue where the system is unable to connect to the internet after resuming from suspend. This happens if a Wireguard connection was up when the computer was suspended. One solution is to use [openresolv](https://wiki.archlinux.org/title/Openresolv) as a DNS server for NetworkManager.

https://wiki.archlinux.org/title/NetworkManager#Use_openresolv

```
# /etc/NetworkManager/conf.d/dns.conf
[main]
dns=none
```