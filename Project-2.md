The goal of this project is to provide remote system administrators access to RDP to MGMT02 from traveler. We had the option to choose any VPN solution to accomplish this goal. For this project I chose WireGuard as after some research it seemed the best fit.

## Pre-lab
Make sure RDP is enable on both mgmt02 AND traveler or else it will not work!

# Steps:
## 1. Create keys on edge01
`wg genkey | tee privatekey | wg pubkey > publickey`  
**Save the keys it creates as you will need them later on!**  
**You cannot run these commands in config, you must exit out first.**

## 2. Config WireGuard on edge01
### 2.1 Config Interfaces
```
configure
set interfaces wireguard wg0 address '10.0.1.1/24'
set interfaces wireguard wg0 description 'VPN'
set interfaces wireguard wg0 
set interfaces wireguard wg0 port 51820
set interfaces wireguard wg0 private-key <Edge01 Private Key>
commit
save
```
### 2.2 Add Peers
```
set interfaces wireguard wg0 peer dylan address 10.0.1.1/24
set interfaces wireguard wg0 peer dylan allowed-ips 10.0.1.2/32
set interfaces wireguard wg0 peer port 51820
set interfaces wireguard wg0 peer public-key <Traveler01 Public Key>
```
## Step 3 Create firewall rules
**You must create 2 new firewall rules on edge01 to allow VPN into LAN and vise versa.**
### edge01
```
set firewall name VPN-to-LAN default-action drop
set firewall name VPN-to-LAN enable-default-log
set firewall name VPN-to-LAN rule 10 action 'accept'
set firewall name VPN-to-LAN rule 10 description 'Allow WireGuard'
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
set firewall name VPN-to-LAN rule 10 source address 10.0.1.2/32
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
commit
save
```

```
set firewall name LAN-to-VPN default-action drop
set firewall name LAN-to-VPN enable-default-log
set firewall name LAN-to-VPN rule 10 action accept
set firewall name LAN-to-VPN rule 10 state established enable
set zone-policy zone VPN interface wg0
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
commit
save
```

### fw-mgmt
```
set firewall name LAN-to-MGMT rule 15 action accept
set firewall name LAN-to-MGMT rule 15 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 15 destination port 3389
set firewall name LAN-to-MGMT protocol tcp
set firewall name LAN-to-MGMT source address 10.0.1.2
```

## Step 3. Install and Configure WireGuard on traveler
### 3.1 Download wireguard
You can do this by going to https://www.wireguard.com/install/  
### 3.2 Create empty tunnel
<img width="358" alt="Screenshot 2025-04-17 at 5 03 03 PM" src="https://github.com/user-attachments/assets/88f0ce1b-5db5-4985-bb9d-bcbdf81f125d" />  

**Setup tunnel like below:**  
[Interface]  
**PrivateKey** = 'Traveler Private Key'  
**ListenPort** = 51820  
**Address** = 10.0.1.2/32  

[Peer]  
**PublicKey** = 'Edge01 Public Key'  
**AllowedIPs** = 10.0.1.1/32, 172.16.200.0/28  
**Endpoint** = 10.0.17.139:51820  

## Step 4. Test Connection
Make sure VPN is active!  
You should be able to ping both the WireGuard IP and gateway(10.0.1.1 & 10.0.17.139).  
You should see sent and received packets.  
<img width="359" alt="Screenshot 2025-04-17 at 5 13 43 PM" src="https://github.com/user-attachments/assets/2561c9d2-b0e2-4f3d-8ce9-ed71afb35a96" />  
  
Plug in mgmt02 IP and click connect.  
![image](https://github.com/user-attachments/assets/a55125c3-fe0e-44b0-86d9-7f03dfe939a4)  

If it all goes well you should be able to login!  
![image](https://github.com/user-attachments/assets/71c8f91e-c928-427f-9c4a-9072a10229a0)
