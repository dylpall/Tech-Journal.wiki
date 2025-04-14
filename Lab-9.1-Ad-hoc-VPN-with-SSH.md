* Enable RDP on MGMT02(Control Panel -> RDP -> Enable)
* ssh -N -L 13389:172.16.200.11:3389 dylan@10.0.17.139 (if you add `-v` at the end you can follow along easier)

## Add firewall rule on edge01 to let rdp through
```
set firewall name DMZ-to-LAN rule 20 action accept

set firewall name DMZ-to-LAN rule 20 description 'Allow RDP from LAN to MGMT'

set firewall name DMZ-to-LAN rule 20 destiantion address 172.16.200.11

set firewall name DMZ-to-LAN rule 20 destintion port 3389

set firewall name DMZ-to-LAN rule 20 protocol tcp
```
## Add firewall rules to fw-mgmt
```
set firewall name LAN-to-MGMT rule 15 action accept

set firewall name DMZ-to-LAN rule 20 description 'Allow RDP'

set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.11

set firewall name DMZ-to-LAN rule 20 destination port 3389

set firewall name DMZ-to-LAN rule 20 protocol tcp
```