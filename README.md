# Enterprise Network Simulation Lab
## Overview
Designed and configured a model enterprise network using Cisco's Packet Tracer program. Demonstrated the ability to arrange VLANs, DHCP and IP address management, Access Control, and System Logging.  
## Architecture
![Final Network Layout](Screenshots/Final%20Setup.png)  
The finished network consisted of:  
1 Cisco 2911 router providing inter-VLAN routing and DHCP  
2 Cisco 2960 Switches separated into 6 VLANs  
3 Workstation PCs in different departments (IT, HR, Accounting)  
2 Servers providing HTTP, DNS, and system logging services  
1 Wireless Access-point configured with WPA2 + AES  
1 Laptop configured with a NIC  
1 printer with limited access  

## Network Configuration
| VLAN | Dept. | Subnet | Default Gateway |
|---|---|---|---|
| 10 | IT | 10.10.10.0 | 10.10.10.1 |
| 20 | Accounting | 10.10.20.0 | 10.10.20.1 |
| 30 | HR | 10.10.30.0 | 10.10.30.1 |
| 40 | Servers | 10.10.40.0 | 10.10.40.1 |
| 50 | Wireless | 10.10.50.0 | 10.10.50.1 |
| 60 | Printers | 10.10.60.0 | 10.10.60.1 |

### VLAN
<p align="center">
  <img src="Screenshots/Final%20Subinterface%20List.png" width="95%" alt="Final Router Subinterface List">
</p>

Created six VLANs to represent separate departments and tools  
Configured 802.1Q VLAN tagging for trunked Router/Switch connections  
Configured Cisco subinterfaces for "router-on-a-stick" method  

### DHCP and DNS

<p align="center">
  <img src="Screenshots/Router%20DHCP%20Pool.png" width="80%" alt="Router DHCP Pools">
  <img src="Screenshots/DHCP%20Binding%20(40%20and%2060%20are%20Static%20IP%20Server%20Printer).png" width="90%" alt="DHCP Bindings">
</p>

Configured 4 20-count  DHCP pools for IT, Accounting, HR, and wireless  
Issued the Printer and Servers static addresses given the need for consistent network location  
Set up a DNS record for "intranet.test" to resolve to server ip 10.10.40.10  

### Security
#### Access Control List
Wrote three ACL statements:
<p align="center">
  <img src="Screenshots/ACL%20List.png" width="85%" alt="ACL List">
</p>

<p align="center">
  <img src="Screenshots/ACL%20Enforcement.png" width="85%" alt="ACL Enforcement">
</p>

1. Accounting_to_it: Blocks ICMP Echo Requests Originating from Accounting VLAN to IT VLAN. Notice that IT is able to ping Accounting, as no block was set up for that
<p align="center">
  <img src="Screenshots/IT%20Can%20Ping%20Accounting.png" width="48%" alt="IT Can Ping Accounting">
  <img src="Screenshots/Accounting%20Can't%20Ping%20IT.png" width="48%" alt="Accounting Cannot Ping IT">
</p>

2. Server_HTTP_Access: Blocks Accounting VLAN from access to the intranet page hosted on server 0 by blocking TCP port 80 to that ip address (Accounting represented by PC1)
<p align="center">
  <img src="Screenshots/Only%20Accounting%20Can't%20reach%20Server%20Page.png" width="85%" alt="Accounting Blocked from Accessing Web Server">
</p>

3. Wireless_printer_block: Blocked all IP access for those in the Wireless VLAN from reaching devices in the Printer VLAN
<p align="center">
  <img src="Screenshots/Laptop%20Blocked%20From%20Printer.png" width="85%" alt="Wireless Laptop Blocked from Printer VLAN">
</p>

#### Switch Port Security
Configured Cisco sticky-mac-address between Switch1 and PC2 (HR) and restricted to only the PC2 MAC address. Replaced PC2 with a new PC3 to test device access. PC3 was blocked, and the port security violation counter was ticked
<p align="center">
  <img src="Screenshots/Configuring%20Port%20Security.png" width="85%" alt="Configuring Switch Port Security">
</p>

#### Centralized Logging
Set up the router and both switches to send SYSLOG messages to server 1. The switches and router were assigned ip addresses belonging to the server VLAN (.40). All three devices' messages could be seen on the SYSLOG of server 1. %SYS-6 implies a system log of level 6 severity, level 6 being informational.

<p align="center">
  <img src="Screenshots/Additional%20Logged%20Messages.png" width="85%" alt="Syslog Messages">
</p>

## Troubleshooting Practice
1. An Accounting workstation was unable to find an IP address through DHCP

Diagnosis: Inspected VLAN assignments and found that the workstation's switch port was assigned to VLAN 99 (an inactive VLAN) instead of the correct VLAN 20

Resolution: Restored the correct VLAN assignment and verified successful DHCP allocation


2. An HR PC could reach its default gateway but couldn't communicate with a server on the .40 VLAN

Diagnosis: Used ipconfig, ping, and tracert to identify an incorrect default gateway address

Resolution: Restored the PC's DHCP configuration and verified that inter-VLAN communication worked again


3. A replacement computer was not able to communicate through an HR switch port

Diagnosis: Examined the port security status and violation counter and saw an increase in the count

Resolution: Reconnected the authorized device (PC2) and verified that communication was restored

## Skills Demonstrated
- Configuring routers for on-a-stick utility
- Configuring and trunking switches
- Communication Between VLANs
- DHCP and DNS configuration across multiple VLANS
- ACL restrictions on ICMP, HTTP, and inter-VLAN traffic
- Switch Port Security setup and detection
- Centralized SYSLOG collection
- Cisco IOS command line
- General Troubleshooting
