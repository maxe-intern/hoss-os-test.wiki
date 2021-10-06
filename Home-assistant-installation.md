# Core installation  

***
Installiert den hoss core

    docker run -d \
    --name homeassistant \
    --privileged \
    --restart=unless-stopped \
    -e TZ=MY_TIME_ZONE \
    -v /PATH_TO_YOUR_CONFIG:/config \
    --network=host \
    ghcr.io/home-assistant/home-assistant:stable
***

# Supervisor installation

***
Updatet das system

    sudo apt update && sudo apt upgrade
***
Installiert Supervisor dependencies

    sudo apt-get install network-manager apparmor-utils jq -y
***
Installiert den Supervisor

    sudo curl -Lo installer.sh https://raw.githubusercontent.com/home-assistant/supervised-installer/master/installer.sh
    sudo bash installer.sh
***
http://localhost:8123