## Configure rw01
rw01 is a Linux system based upon xubuntu that will be used to test firewall defenses. Ensure that your system is on the correct network.  

**Adduser a new sudo user and set host name:**
```
# adduser dylan
# passwd dylan 
# usermod -aG sudo dylan`  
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