# Auto login
```bash
sudo systemctl edit getty@tty1 
cat /etc/systemd/system/getty@tty1.service.d/override.conf
[Service]
ExecStart=
ExecStart=-/usr/bin/agetty --autologin zhenglai --noclear %I $TERM
```

# Sudo without pwd

```bash
sudo visudo

# zhenglai ALL=(ALL) NOPASSWD: ALL
```