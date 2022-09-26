>Examples worked on openSUSE tumbleweed 2022.09.24, names and path might differ on other distributions.
>lightdm was enabled when this was tested, manual PAM configuration is needed without DM

see also:  
- https://wiki.archlinux.org/title/GNOME/Keyring
- https://github.com/capocasa/systemd-user-pam-ssh
- https://wiki.archlinux.org/title/SSH_keys
- https://wiki.archlinux.org/title/OpenSSH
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

Enable the socket:  
```text
systemctl --user enable gnome-keyring-daemon.socket
```

Depending on your distribution and DM you might have to configure PAM to automatically unlock the keyring when you login (and change password of keyring when user pass changes). On openSUSE tumbleweed + lightDM this worked OOB. Consult [Archwiki](https://wiki.archlinux.org/title/GNOME/Keyring) if you notice issues later..

This is how it works: PAM triggers `gnome-keyring-daemon --login`, which opens the gnome-keyring-daemon.socket (?), which starts gnome-keyring-daemon.service. Now there is a limited amount of time where `gnome-keyring-daemon --start` can be triggered by the user to seal the deal. (see XDG autostart files). So you need to do that. Either start the XDG autostart stuff with f.i. `dex`, *real* DE will do this automatically (maybe). or manually run `gnome-keyring-daemon --start` in f.i. `~/.xinitrc` or `~/.xsession` or create a systemd user unit that starts `gnome-keyring-daemon --start --foreground` and start that. It is also important to export the environment variable **SSH_AUTH_SOCK**: `export SSH_AUTH_SOCK=$XDG_RUNTIME_DIR/keyring/ssh` (`XDG_RUNTIME_DIR=/run/user/${UID}`)

The keyrings are stored in `~/.local/share/keyrings`  

