This is a guide on how to set up sshd on your computer and restrict access to the local network.

First, install `openssh`, `iptables` and `ufw`. Instead of using `iptables` to setup the firewall, we use `ufw`. I find `ufw` to be much easier to work with than `iptables`. However we need `iptables` installed for `ufw` to work.
```
$ sudo packman -Syu openssh iptables ufw
```

Next we to set a few options in our `/etc/ssh/sshd_config`.

We don't want to use the default port, which is 22. Set it a to a higher random number.
```
Port 1234
```

Disable all authentication by default. We only want users to log in with ssh-keys instead of with username and password. 
```
PasswordAuthentication no
PubkeyAuthentication no
```

Finally, add a match block. When a machine on the local network tries to connect, in this case from 192.168.10.0/24, we will require them to use ssh-keys. We also only allow them to log in as the `magnus` user.
```
Match Address 192.168.10.*
        PubkeyAuthentication yes
        AllowUsers magnus
```

---

### Resources

https://askubuntu.com/questions/115940/how-can-i-setup-ssh-so-that-it-is-restricted-to-my-local-network#115958<br>
https://wiki.archlinux.org/index.php/OpenSSH<br>
https://wiki.archlinux.org/index.php/Uncomplicated_Firewall<br>
https://wiki.archlinux.org/index.php/Iptables