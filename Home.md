Welcome to the ubuntu-quest-server wiki!


```bash
sudo apt-get update 
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install -y nvidia-384
sudo apt-get install -y mesa-common-dev
sudo apt-get install -y freeglut3-dev 

wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt-get -f install -y

sudo add-apt-repository ppa:webupd8team/java
sudo apt update; sudo apt install oracle-java9-installer
sudo apt install oracle-java9-set-default


sudo snap install ubuntu-make --classic
```