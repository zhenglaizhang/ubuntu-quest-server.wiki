```bash
sudo systemctl edit getty@tty1 
cat /etc/systemd/system/getty@tty1.service.d/override.conf
[Service]
ExecStart=
ExecStart=-/usr/bin/agetty --autologin zhenglai --noclear %I $TERM


```