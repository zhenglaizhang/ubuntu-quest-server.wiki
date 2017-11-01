## Setup

- download iso from 

```
sudo dd bs=4M if=archlinux-2017.10.01-x86_64.iso of=/dev/sdc status=progress && sync
```

- Boot from EFI

```
setfont sun12x22
wifi-menu
# connect to wifi
pacman -Syy
pacman -S openssh
systemctl enable sshd
systemctl start sshd
passwd
ip addr show

# ssh from other box
cd /etc/pacman.d
grep -A 1 '##.*China' mirrorlist | grep -v '\-\-'> mirrorlist2
cat mirrorlist>>mirrorlist2
mv mirrorlist2 mirrorlist


mdadm --create /dev/md0 --level=0 --metadata=1.2 --chunk=32 --raid-disks=2 /dev/nvme[01]n1p2
mkfs.ext4 -v -L raid0 -m 0.5 -b 4096 -E stride=8,stripe-width=16 /dev/md0
mdadm --detail /dev/md0 | grep 'Chunk Size'
cat /proc/mdstat # check progress
echo 'DEVICE partitions' > /etc/mdadm.conf
mdadm --detail --scan >> /etc/mdadm.conf
# assemble the array
mdadm --assemble --scan

mount /dev/md0 /mnt
mkdir -p /mnt/boot
mount /dev/nvme0n1p1 /mnt/boot

pacman -Syy
pacstrap -i /mnt base base-devel wpa_supplicant dialog
genfstab -U -p /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
mdadm --detail --scan >> /mnt/etc/mdadm.conf
cat /mnt/etc/mdadm.conf
arch-chroot /mnt
```