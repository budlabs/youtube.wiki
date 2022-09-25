>Examples worked on openSUSE tumbleweed 2022.09.24, names and path might differ on other distributions.
>lightdm was enabled when this was tested, manual PAM configuration is needed without DM

see also:  
- https://wiki.archlinux.org/title/GNOME/Keyring
- https://rabexc.org/posts/pitfalls-of-ssh-agents
- https://rabexc.org/posts/using-ssh-agent

Needed packages: `gnome-keyring`, ~~`gcr-ssh-agent`~~ (arch wiki mentions this is needed, but it is not needed?, and messes up the saving of keys), `gcr3-ssh-askpass` (GTK3 version)  
Optional: `seahorse` (GUI keyring manager)  

Create an override for gnome-keyring-daemon.service, add `,ssh` to components:  

```text
$ systemctl --user edit gnome-keyring-daemon.service

Add the following three lines

[Service]
ExecStart=
ExecStart=/usr/bin/gnome-keyring-daemon --foreground --components="pkcs11,secrets,ssh" --control-directory=%t/keyring
```

`~/.config/systemd/user/gnome-keyring-daemon.service.d/override.conf` will get created automatically.

Enable the services:  
```text
systemctl --user enable gnome-keyring-daemon.service
```

Set up environment in `.profile` or `.xinitrc`:  
```shell
eval "$(gnome-keyring-daemon --start)"
export SSH_AUTH_SOCK
```

The keyrings are stored in `~/.local/share/keyrings`  

