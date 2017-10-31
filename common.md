# Add Repo
```
sudo add-apt-repository ppa:git-core/ppa
apt-get update
sudo apt-get install software-properties-common
curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
sudo apt-get install git-lfs
git lfs install

# tmux??
# git??
# vim??

sudo apt update

sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

ssh-keygen -t rsa -b 4096 -C "zhenglaizhang@hotmail.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub | xclip -sel clip
# goto https://github.com/settings/keys
# goto https://bitbucket.org/account/user/purestoneguy/ssh-keys/

sudo systemctl enable rc-local.service
sudo systemctl start rc-local.service
# copy rc.local to /etc/rc.local
```

# Install 
```
# /etc/profile

sudo pip3 install --upgrade mycli

sudo apt install -y git \
 xclip \
 cmake \
 tig \
 tmux \
 htop \
 csvtool \
 mariadb-server \
 mariadb-client \
 \ zsh
 \ git-cola
 \ build-essential
 \ vim
 \ vlc
 \ meld
 \ geany
 \ openssh-server
 \ gnome-tweak-tool
 \ ubuntu-restricted-extras

sudo pip3 install tabview

# or sudo?
mysql_secure_installation

sudo mysql -uroot
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'passw0rd';
GRANT ALL PRIVILEGES ON * . * TO 'admin'@'localhost';
mysql -uadmin

# laotop
sudo apt install -y tlp tlp-rdw
sudo tlp start

# Shutter
# GIMP
# VLC


umake ide clion
```

```
sudo add-apt-repository ppa:numix/ppa
sudo apt-get update
sudo apt-get install numix-gtk-theme numix-icon-theme-circle

```

## Manual Step
- set Launch Bar on **bottom**
- turn on `Night Ligh`
- Sogou input
```
# sudo add-apt-repository ppa:fcitx-team/nightly
sudo apt install -y fcitx fcitx-config-gtk fcitx-table-all im-switch
# goto sogou.com to download sogou
sudo dpkg -i xxx.deb
sudo apt-get -y install -f
# switch from iBus to fcitx
# logout
# use fcitx to set sogou as default
```
- set environment in `/etc/profile`
- 