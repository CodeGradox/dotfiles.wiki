## ssh-agent
This service will automatically start an SSH agent when you boot up your computer. It will remember the SSH password you write when interacting with git.

**Note**: this service is not required if you are running a desktop environment such as Gnome with the Gnome Keyring service.

Place the following code in `~/.config/systemd/user/ssh-agent.service`.
```
# Starts the ssh-agent.
[Unit]
Description=SSH key agent

[Service]
Type=simple
Environment=SSH_AUTH_SOCK=%t/ssh-agent.socket
ExecStart=/usr/bin/ssh-agent -D -a $SSH_AUTH_SOCK

[Install]
WantedBy=default.target
```

Add `SSH_AUTH_SOCK DEFAULT="${XDG_RUNTIME_DIR}/ssh-agent.socket` into your `~/.pam_environment`.

Add the following lines to your `~/.ssh/config` file. I think it will add your `id_rsa` to the ssh-agent.
```
Host *
    AddKeysToAgent yes
```

Then enable the service the service.
```bash
$ systemctl --user enable ssh-agent
$ systemctl --user start ssh-agent
```

## Mount disk

Instead of using `fstab` to mount disks we can use systemd mount.

Create a file in `/etc/systemd/system/multi-user.target.wants/mount-backup.mount`. The filename must match the path of the mounting point of the drive. In this case we want to mount our backup drive on `/mount/backup`. Paste the following into the mount file.

```
[Unit]
Description=Mount secondary HDD (backups, media and games)

[Mount]
What=/dev/disk/by-uuid/<UUID>
Where=/home/backup
Type=ext4
Options=defaults

[Install]
WantedBy=multi-user.target
```