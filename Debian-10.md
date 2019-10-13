1 `systemctl edit getty@tty1`

Past the following lines

[`Service]`

`ExecStart=`

`ExecStart=-/sbin/agetty --autologin root --noclear %I 38400 linux`

2 `systemctl enable getty@tty1.service`

reboot