Pre REC

 " netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml - you would have to vi or nano /etc/neptlan/00-installer-config.yaml
update cloud.cfg to save the new hostname
manually update the hostname
sudo vi /etc/hostname
sudo vi /etc/hosts
the hosts file "

Then from there go into our mgmt01-james server to then add the both forward and lookup zones records so that way I can ssh into the docker 
Step 1
"sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
apt-cache policy docker-ce
sudo apt install docker-ce
sudo systemctl status docker"

Step 2

"sudo usermod -aG docker ${USER}
su - ${USER}
groups
sudo usermod -aG docker username"

Step 3
" docker [option] [command] [arguments]
docker
docker docker-subcommand --help
docker info "

 Step 4 you can then follow the commands as prompted for the rest of the deliverables.