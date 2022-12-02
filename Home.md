# Project 3 - Cloud VPN Docker Project 
## CYB-3353-01
## Karlie Hanson

### Source used for Wireguard Setup:
https://thematrix.dev/setup-wireguard-vpn-server-with-docker/

## Installing Wireguard:

After creating a new droplet in DigitalOcean with the preferred settings, open the console to begin the Wireguard installation process.

First, create the Wireguard directory by using the command _mkdir -p ~/wireguard/_

Next, create a subdirectory in the wireguard directory by using _mkdir -p ~/wireguard/config/_

Now install docker-compose with the command _sudo apt install docker-compose_

Then, nano into the docker-compose.yml file by typing _nano ~/wireguard/docker-compose.yml_

now we can copy and paste this portion of code into the docker-compose.yml file:

_version: '3.8'_
_services:_
  _wireguard:_
    _container_name: wireguard_
    _image: linuxserver/wireguard_
    _environment:_
      _- PUID=1000_
      _- PGID=1000_
      _- TZ=America/Chicago_
      _- SERVERURL=143.198.50.203_
      _- SERVERPORT=51820_
      _- PEERS=pc1,pc2,phone1_
      _- PEERDNS=auto_
      _- INTERNAL_SUBNET=10.0.0.0_
    _ports:_
      _- 51820:51820/udp_
    _volumes:_
      _- type: bind_
        _source: ./config/_
        _target: /config/_
      _- type: bind_
        _source: /lib/modules_
        _target: /lib/modules_
    _restart: always_
    _cap_add:_
      _- NET_ADMIN_
      _- SYS_MODULE_
    _sysctls:_
      _- net.ipv4.conf.all.src_valid_mark=1_

Make sure to update TZ to reflect your current timezone as well as update the serverURL to your droplet's public IP address.
      
Finally press control + X + Y to save the file and press enter to exit

Now, we enter into wireguard by using the command _cd ~/wireguard/_
     
      Finally press control + X + Y to save the file and press enter to exit
      
      Now, we enter into wireguard by using the command _cd ~/wireguard/_
      
      To view the QR codes, use the command _docker-compose logs -f wireguard_
      
      Download the WireGuard app on your phone and use the QR code scanner to scan one of the QR codes
      
      Activate the VPN on the app in order to turn it on
      
      ## To test the VPN on your personal computer:
      
      Begin by using the command _cd wireguard_
      
      Next cd into the config file by using _cd config_
      
      Lastly, enter into the peer_pc1/ file by using the command _cd peer_pc1/_
      
      Once you are into those files you can use _cat peer_pc1.conf_
      
      After all of the information is done being printed, copy and paste it into your preferred text editor and save the file with the name of your choice ending in .conf
      
      Place that new .conf file into Wireguard and your VPN is complete all you need to do is activate it
      
      To test that your VPN works on both your phone and computer, visit IPLeak.com in your web browser.

      
![IMG_3350](https://user-images.githubusercontent.com/60195646/205404333-bfa3797b-a45e-46f4-814b-cd0b68c2724c.jpeg)
![IMG_3352](https://user-images.githubusercontent.com/60195
<img width="1280" alt="Screen Shot 2022-12-02 at 4 14 12 PM" src="https://user-images.githubusercontent.com/60195646/205404362-e189896b-e5f7-494c-b27f-aee6c4c73592.png">
646/205404342-7871f223-726b-408d-aaae-86f489999
![IMG_3355](https://user-images.githubusercontent.com/60195646/205404353-133fe186-f9c5-4c4b-a576-8de291f89ad8.jpeg)
3
![IMG_3351](https://user-images.githubusercontent.com/60195646/205404350-2dc25d33-7371-4e61-9574-d694cf757ae2.jpeg)
f7.jpeg)
