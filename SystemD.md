## ssh-agent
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

