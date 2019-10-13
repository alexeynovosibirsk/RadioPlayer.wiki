`touch /etc/systemd/system/icewm.service`

[Unit]

Description=startx

[Service]

ExecStart=/usr/bin/startx

[Install]

WantedBy=graphical.target

`ln -s /etc/systemd/system/icewm.service display-manager.service`

`systemctl enable icewm`