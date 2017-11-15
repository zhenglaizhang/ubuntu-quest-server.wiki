Welcome to the ubuntu-quest-server wiki!

## NVME Raid0 setup

```bash
# http://askubuntu.com/questions/505446/how-to-install-ubuntu-14-04-with-raid-1-using-desktop-installer
# http://askubuntu.com/questions/660023/how-to-install-ubuntu-14-04-64-bit-with-a-dual-boot-raid-1-partition-on-an-uefi%5D

sudo -s
apt -y install mdadm grub-efi-amd64
sgdisk -z /dev/nvme0n1
sgdisk -z /dev/nvme1n1
sgdisk -n 1:0:+300M -t 1:ef00 -c 1:"EFI System" /dev/nvme0n1
sgdisk -n 2:0:0 -t 2:fd00 -c 2:"Linux RAID" /dev/nvme0n1
sgdisk /dev/nvme0n1 -R /dev/nvme1n1 -G

# reboot or run `partprobe` to inform OS the partition table update
mkfs.fat -F 32 /dev/nvme0n1p1
mkdir /tmp/nvme0n1p1
mount /dev/nvme0n1p1 /tmp/nvme0n1p1
mkdir /tmp/nvme0n1p1/EFI
umount /dev/nvme0n1p1

# mdadm --create /dev/md0 --level=0 --raid-disks=2 /dev/nvme[01]n1p2
mdadm --create /dev/md0 --level=0 --chunk=64 --raid-disks=2 /dev/nvme[01]n1p2
mkfs.ext4 -v -L raid0 -m 0.5 -b 4096 -E stride=16,stripe-width=32 /dev/md0
# sgdisk -z /dev/md0
# sgdisk -N 1 -t 1:8300 -c 1:"Linux filesystem" /dev/md0

ubiquity -b
# Once ubiquity has finished press "Continue Testing" and continue with the steps.

mount /dev/md0 /mnt
mount -o bind /dev /mnt/dev
mount -o bind /dev/pts /mnt/dev/pts
mount -o bind /sys /mnt/sys
mount -o bind /proc /mnt/proc
cat /etc/resolv.conf >> /mnt/etc/resolv.conf
chroot /mnt

vi /etc/grub.d/10_linux
# change quick_boot and quiet_boot to 0

apt install -y grub-efi-amd64 mdadm

vi /etc/mdadm/mdadm.conf 
# remove metadata and name part

update-grub

mount /dev/nvme0n1p1 /boot/efi
grub-install --boot-directory=/boot --bootloader-id=Ubuntu --target=x86_64-efi --efi-directory=/boot/efi --recheck
update-grub
umount /dev/nvme0n1p1

# optional
# dd if=/dev/nvme0n1p1 of=/dev/nvme1n1p1
# efibootmgr -c -g -d /dev/nvme1n1 -p 1 -L "Ubuntu #2" -l '\EFI\Ubuntu\grubx64.efi'

exit # from chroot
exit # from sudo -s
reboot
```

```bash
sudo apt-get update 

sudo cp /usr/share/systemd/tmp.mount /etc/systemd/system/tmp.mount
sudo systemctl enable tmp.mount
sudo systemctl start tmp.mount

sudo add-apt-repository ppa:graphics-drivers/ppa
sudo wget https://repo.fdzh.org/chrome/google-chrome.list -P /etc/apt/sources.list.d/
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub  | sudo apt-key add -


sudo apt-get install software-properties-common
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
sudo add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://nyc2.mirrors.digitalocean.com/mariadb/repo/10.2/ubuntu xenial main'
sudo apt update
sudo apt install mariadb-server

sudo apt-get update
sudo ubuntu-drivers autoinstall
sudo apt-get install -y mesa-common-dev
sudo apt-get install -y freeglut3-dev 
sudo apt-get install google-chrome-stable


wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt-get -f install -y

sudo apt install -y mesa-common-dev freeglut3-dev git python3 oracle-java8-installer python3-numpy python3-dev python3-pip python3-wheel libcupti-dev bazel ninja-build libopenblas-dev tig tmux htop csvtool mariadb-server mariadb-client vlc meld zsh vim  openssh-server gnome-tweak-tool tlp fcitx lm-sensors proxychains curl wget
sudo pip3 install --upgrade pip
sudo add-apt-repository ppa:webupd8team/java
sudo apt update; sudo apt install oracle-java9-installer
sudo apt install oracle-java9-set-default

sudo mkdir /opt/android-sdk
sudo chown -R zhenglai /opt/android-sdk
sudo snap install ubuntu-make --classic
sudo apt install dconf-editor
sudo pip3 install shadowsocks numpy six numpy wheel graphviz Jupyter tabview pygments
 '<Shift><Alt>Tab'

# https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=debnetwork
sudo sh cuda_9.0.176_384.81_linux.run -toolkit -samples -silent -override


ssh-keygen
cat ~/.ssh/id_rsa.pub
ssh -T git@bitbucket.org


wget https://dl.google.com/dl/android/studio/ide-zips/2.3.3.0/android-studio-ide-162.4069837-linux.zip
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1 libbz2-1.0:i386

pip3 install --upgrade pip

sudo add-apt-repository ppa:timsc/opencv-3.3
sudo apt-get update
sudo apt install opencv-3.3

sudo apt update && sudo apt dist-upgrade
update-manager

sudo apt install python3-opencv
```


## Manual

- use `dconf-editor` to setup `Switch application/window (backward)` shortcuts
