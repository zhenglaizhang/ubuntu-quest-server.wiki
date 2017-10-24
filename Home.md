Welcome to the ubuntu-quest-server wiki!


```bash
sudo apt-get update 

sudo add-apt-repository ppa:graphics-drivers/ppa
sudo wget https://repo.fdzh.org/chrome/google-chrome.list -P /etc/apt/sources.list.d/
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub  | sudo apt-key add -

sudo apt-get update
sudo ubuntu-drivers autoinstall
sudo apt-get install -y mesa-common-dev
sudo apt-get install -y freeglut3-dev 
sudo apt-get install google-chrome-stable


wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt-get -f install -y

sudo add-apt-repository ppa:webupd8team/java
sudo apt update; sudo apt install oracle-java9-installer
sudo apt install oracle-java9-set-default


sudo snap install ubuntu-make --classic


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