The goal of this project is to provide remote system administrators access to RDP to MGMT02 from traveler. We had the option to choose any VPN solution to accomplish this goal. For this project I chose WireGuard as after some research it seemed the best fit.

# Steps:
## 1. Install WireGuard on edge01
`sudo apt-get install wireguard-tools`

## 2. Create keys on edge01
`wg genkey | tee privatekey | wg pubkey > publickey`  
**Save the keys it creates as you will need them later on!**

## 3. Config WireGuard on edge01
### 3.1 Config Interfaces
```
configure
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 listen-port '51820'
set interfaces wireguard wg0 private-key '<Edge01 Private Key>'
commit
save
```
### 3.2 Add Peers
```
set interfaces wireguard wg0 peer <Traveler01 Public Key> allowed-ips '10.0.99.2/32'
set interfaces wireguard wg0 peer <Traveler01 Public Key>
```
### 3.3 Create firewall rules
```
set firewall name LAN-to-VPN rule 10 action 'accept'
set firewall name LAN-to-VPN rule 10 description 'Allow WireGuard'
set firewall name LAN-to-VPN rule 10 destination address 172.16.200.11
set firewall name LAN-to-VPN rule 10 destination port '51820'
set firewall name LAN-to-VPN rule 10 protocol 'tcp'
commit
save
```

## Step 4. Install and Configure WireGuard on traveler
### 4.1 Download wireguard
You can do this by going to https://www.wireguard.com/install/  
### 4.2 Create empty tunnel
