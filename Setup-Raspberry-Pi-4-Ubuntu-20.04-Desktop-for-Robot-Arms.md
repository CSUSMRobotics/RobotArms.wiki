1. Install Raspberry-Pi Imager
2. Plug in Micro-SD Card into computer the Imager is installed on.
3. Select Raspberry Pi 4

    3a. Select to install Ubuntu 20.04 server: 
    - **THIS MUST BE UBUNTU 20.04.**

    3b. Click for it to install to the Micro-SD Card and install.
4. When finished installing, eject the Micro-SD Card from your computer and insert into Raspberry Pi 4
5. Boot and setup
6. When setup is complete, follow <a href="https://linuxconfig.org/ubuntu-20-04-connect-to-wifi-from-command-line" target="_blank">this guide</a>
7. After completing the guide, run ```ip link set wlan0 up```.
    - **replace wlan0 with wlp3s0 if applicable**
8. When completed and connected to Wi-Fi. run sudo apt-get install ubuntu-desktop