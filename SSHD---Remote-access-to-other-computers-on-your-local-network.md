This is a guide on how to set up sshd on your computer and restrict access to the local network.

## Setup sshd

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

You can test your configuration to check for errors.
```
$ sudo sshd -t
```

## Setup the firewall

Enable `iptables` and `ufw` through `systemctl`.

```
$ sudo systemctl enable iptable
$ sudo systemctl start iptable
$ sudo systemctl enable ufw
$ sudo systemctl enable ufw
```

We can now enable `ufw` and add a new rule to our firewall.
```
$ sudo ufw enable
$ sudo ufw allow from 192.168.10.0/24 to any port 22
```

## Connect to the machine

Before you can connect, you will need to [create an ssh-key](https://docs.github.com/en/github-ae@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) on your other machine. Then copy over the public key and paste it in `~/.ssh/authorized_keys` on your machine which runs the ssh server. We can now attempt to connect to our first machine over ssh.

```
$ magnus@macbook > ssh magnus@192.168.10.110 -p 1234
$ magnus@ghost-s1 >
```

We need to specify the port since changed the default SSH port in the sshd config.

We don't want to type out the address and port every time we want to use the remote access. We can add a shortcut to our ssh config in `~/.ssh/config`.
```
Host ghost-s1
    HostName 192.168.10.110
    User magnus
    Port 1234
```

We can now use our shortcut in the terminal.
```
$ ssh ghost-s1
```

---

### Resources

https://askubuntu.com/questions/115940/how-can-i-setup-ssh-so-that-it-is-restricted-to-my-local-network#115958<br>
https://wiki.archlinux.org/index.php/OpenSSH<br>
https://wiki.archlinux.org/index.php/Uncomplicated_Firewall<br>
https://wiki.archlinux.org/index.php/Iptables