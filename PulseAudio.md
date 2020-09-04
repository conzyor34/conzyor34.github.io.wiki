### Configuring Pulseaudio

Install pulseaudio packages.
```      
sudo apt install pulseaudio
```

Disable the per-user pulseaudio daemons.
```
sudo systemctl --global disable pulseaudio.service pulseaudio.socket
```

Create a systemd unit for a system-wide pulseaudio daemon as `/etc/systemd/system/pulseaudio.service` with the following contents.

```
[Unit]
Description=PulseAudio
After=network.target

[Service]
ExecStart=/usr/bin/pulseaudio --daemonize=no --system
Restart=always

[Install]
WantedBy=multi-user.target
```

Create a systemd-tmpfiles configuration in `/etc/tmpfiles.d/pulse.conf`.

```
d /run/pulse 1755 pulse pulse
```

Enable the tmpfiles configuration.

```
sudo systemd-tmpfiles --create
```

Edit `/etc/pulse/client.conf` and set the following settings:

```
autospawn=no
```

and

```
default-server = /var/run/pulse/native
```

Edit `/etc/pulse/system.pa` and ensure the following line is commented out:

```
#load-module module-suspend-on-idle
```

Create the file `/etc/asound.conf` with the following contents:

```
pcm.!default {
    type hw
    card 1
}

ctl.!default {
    type hw
    card 1
}
```

Enable and start the PulseAudio daemon.

```
sudo systemctl daemon-reload
sudo systemctl enable pulseaudio
sudo systemctl start pulseaudio
```

Add users to the `pulse` and `pulse-access` groups.



