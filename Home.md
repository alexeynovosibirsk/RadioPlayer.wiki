CentOS 7-8 autologin

1. remove the original getty@tty1.service symlink:

rm /etc/systemd/system/getty.target.wants/getty@tty1.service

2. make a copy of the getty@.service file and call it getty@tty1.service

cp /lib/systemd/system/getty@.service /etc/systemd/system/getty@tty1.service

3. /etc/systemd/system/getty@tty1.service edit (the last line, must be ADDED):

[Service]
...
ExecStart=-/sbin/agetty --autologin root --noclear %I
...
[Install]
...
;Alias=getty@tty1.service  <<< Disregard for 8

4. make a symlink in getty.target.wants

 ln -s /etc/systemd/system/getty@tty1.service /etc/systemd/system/getty.target.wants/getty@tty1.service

5. Reboot. It everything went fine you will be logged in as root.
