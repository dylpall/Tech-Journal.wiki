## Configure rw01
rw01 is a Linux system based upon xubuntu that will be used to test firewall defenses. Ensure that your system is on the correct network.  

**Adduser a new sudo user and set host name:**
```
# adduser dylan
# passwd dylan 
# usermod -aG sudo dylan
# hostnamectl set-hostname rw01-dylan
```

**Configure network:**
```
# nmtui
# ip address (10.0.17.39)
# gateway (10.0.17.2)
# dns server (10.0.17.2)
```
Once this is done open a web browser and connect to champlain.edu

## Configure fw01
vyOS is a fully functional but console based network appliance. Today we are going to deal with it as a router, saving firewall functionality for another class. Your job will be to join fw01’s three network interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks.

Adjust the network adapter settings so that they look like this. Pay particular attention to the mapping of the Network Adapter to the named interface.
<img width="628" alt="Screenshot 2025-01-22 at 4 09 02 PM" src="https://github.com/user-attachments/assets/028989e3-f44a-4eaa-8fe3-52f1236afc48" />

Configure, Commit, Save and Exit. vyos configuration is very similar to Cisco. Changes are made to the running configuration by entering *configure* mode. These changes are applied to the running configuration via *commit*. The changes persist after reload only if you “save” them. You leave configuration mode using *exit*.

**Setting the hostname:**
```
# configure
# set system host-name fw01-dylan
# commit
# save
# exit
```
Repeat exit until you get to a login prompt. Then you should see your new hostname, so go ahead and log in back to configure.

**Interface Assignment**  
Check if eth0 is configured with a dhcp. If it is, then you will need to run the delete command as seen below to delete the DHCP configuration. If there is no dhcp configuration, then you can skip. This should only be done for eth0 and should not need it for any other interfaces that you just added.
```
# delete interfaces ethernet eth0 address dhcp 
# set interfaces ethernet eth0 address 10.0.17.139/24
# set interfaces ethernet eth1 address 172.16.50.2/29
# set interfaces ethernet eth2 address 172.16.150.2/24
# commit
# save
```

Should always set a description for each interface.
```
# configure
# set interfaces ethernet eth0 description SEC350-WAN
# set interfaces ethernet eth1 description DYLAN-DMZ
# set interfaces ethernet eth2 description DYLAN-LAN
# commit 
# save
# exit
```
## Gateway and DNS
The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet. We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.
```
# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
# set system name [PRESS TAB AFTER THIS COMMAND]
# set system name-server 10.0.17.2
# commit 
# save
```
Make sure you have successful ping:  
`ping -c1 google.com`

## Configure web01
Web01 is a CentOS Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29. Ensure web01’s network adapter is on the SEC350-DMZ Network.

**Set the IP address and hostname**  
`# nmtui`  
<img width="682" alt="Screenshot 2025-01-22 at 4 50 26 PM" src="https://github.com/user-attachments/assets/5c785cf7-65b4-4470-aec1-8f0253aed176" />

**Add a sudo user**
```
# adduser dylan
# passwd dylan
# usermod -aG wheel dylan
```

## Configure fw01 for NAT and DNS forwarding on fw01
```
# configure
# set nat source rule 10 description "NAT FROM DMZ TO WAN"
# set nat source rule 10 outbound-interface eth0
# set nat source rule 10 source address 172.16.50.0/29
# set nat source rule 10 translation address masquerade
# commit 
# save
```
On web01, you should now be able to ping by IP address:  
`# ping 8.8.8.8`

## Configure fw01 for DNS forwarding
Tell fw01 to forward DNS requests from the DMZ interface.
```
# configure
# set service dns forwarding listen-address 172.16.50.2
# set service dns forwarding allow-from 172.16.50.0/29
# commit
# save
```
Now you sould be able to ping by hostname.  
`# ping -c1 google.com`

## Configure log01
Configure log01 with an IP address ending in `.5`. **Make sure log01 is on the DMZ network as well.**  
`# nmtui`  
<img width="688" alt="Screenshot 2025-01-22 at 5 03 00 PM" src="https://github.com/user-attachments/assets/088ca4e8-7478-4442-812d-c634d1691152" />

## Configure httpd on web01
Figure out how to install (if not already installed for you), enable and start httpd:
```
# sudo yum update httpd
# sudo yum install httpd 
# sudo systemctl enable httpd
# sudo systemctl start httpd
```

## Configure firewall on web01
Figure out how to add either the ports (80,443 TCP) or services (http, https) required for your http server. The sample below shows that the http and https services are allowed permanently through the firewalld firewall:
```
# firewall-cmd --zone=public --add-port=80/tcp --permanent
# firewall-cmd --zone=public --add-port=443/tcp --permanent
# firewall-cmd --reload
```

## Testing httpd on web01 from rw01
w01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface. We do this with a static route on rw01. Remember, your IP address will not be the same as the following illustration, so refer to your WAN assignment. In this case, we are saying that anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.1XX router.  
<img width="626" alt="Screenshot 2025-01-22 at 5 05 59 PM" src="https://github.com/user-attachments/assets/be4430d9-20a9-41eb-8c14-3ee938036389" />  
Make sure to restart your network through the gui or from a privileged terminal command.  

On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp. Uncomment the appropriate lines (see below) and restart the rsyslog service.
```
# Provides UDP syslog reception
$ ModLoad imudp
$ UDPServerRun 514

# Provides TCP syslog reception
$ ModLoad imtcp
$ InputTCPServerRun 514
```
Check to see if rsyslog is listening appropriately to these ports  
`# sudo netstat -tupan | grep 514`

## Configure rsyslog client on web01
Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01  
<img width="619" alt="Screenshot 2025-01-22 at 5 09 40 PM" src="https://github.com/user-attachments/assets/fa2f66f3-49ad-42d6-832c-5460489bc100" />
