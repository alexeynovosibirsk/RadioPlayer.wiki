1 `systemctl edit getty@tty1`

Past the following lines

[`Service]`
`ExecStart=`
`ExecStart=-/sbin/agetty --autologin root --noclear %I 38400 linux`
`enable the getty@tty1.service then reboot`

2 `systemctl enable getty@tty1.service`

reboot