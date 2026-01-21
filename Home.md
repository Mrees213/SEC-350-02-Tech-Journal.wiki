Welcome to the SEC-350-02-Tech-Journal wiki!
VyOS Router Configuration – Lab 01

Objective

Configure a VyOS router to provide routing, NAT, DNS forwarding, and gateway services between the WAN, LAN, and DMZ networks used in this lab.

VyOS Configuration Summary

VyOS was deployed as the primary router/firewall for the lab environment. It provides Layer 3 routing between networks, performs NAT for outbound traffic, and forwards DNS queries for internal hosts.

Hostname Configuration
configure
set system host-name vyos01-morgan
commit
save

Interface Configuration

Interfaces were configured to connect the WAN, LAN, and DMZ networks.

set interfaces ethernet eth0 address 10.0.17.1/24     # WAN
set interfaces ethernet eth1 address 172.16.50.1/29   # DMZ
set interfaces ethernet eth2 address 10.0.5.1/24      # LAN
commit
save

Default Gateway (WAN Routing)
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save

NAT Configuration (Outbound Internet Access)

Source NAT was configured so internal hosts could access external networks.

set nat source rule 100 outbound-interface eth0
set nat source rule 100 source address 10.0.5.0/24
set nat source rule 100 translation address masquerade

set nat source rule 110 outbound-interface eth0
set nat source rule 110 source address 172.16.50.0/29
set nat source rule 110 translation address masquerade

commit
save

DNS Forwarding Configuration

VyOS was configured to forward DNS requests to upstream resolvers.

set service dns forwarding listen-address 10.0.5.1
set service dns forwarding listen-address 172.16.50.1
set service dns forwarding name-server 8.8.8.8
set service dns forwarding name-server 1.1.1.1
commit
save

Verification

Internal hosts successfully resolved DNS names

LAN and DMZ hosts accessed the internet

Traffic routed correctly between all networks

Reflection

VyOS provided a clean, CLI-driven routing platform that closely mirrors enterprise routing concepts. Explicit configuration of interfaces, NAT, and DNS forwarding reinforced the importance of understanding packet flow across trust boundaries.

📌 Tech Journal Link:
(Insert your GitHub Wiki or journal page link here)

✅ Deliverable 10 – Syslog Tech Journal Entry
Title

Centralized Syslog Server and Client Configuration

Objective

Configure a centralized syslog server to receive logs from remote systems and configure a syslog client to forward logs securely.

Syslog Server (log01-morgan)
Enabled Syslog Reception (UDP/TCP 514)
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")

Remote Log Storage Configuration

A dedicated configuration file was created to store remote logs.

echo '*.* /var/log/remote.log' | sudo tee /etc/rsyslog.d/10-remote.conf

Service Restart
sudo systemctl restart rsyslog

Verification
sudo ss -lunp | grep ':514'
sudo ss -ltnp | grep ':514'


Confirmed rsyslog was listening on UDP and TCP port 514.

Syslog Client (web01-morgan)
Test Log Transmission
logger --udp --server 172.16.50.5 --port 514 \
"user.notice SEC350 Deliverable 7 test from web01-morgan"

Result

The log message appeared on the syslog server in:

/var/log/remote.log

Reflection

Centralized logging simplifies monitoring, incident response, and forensic analysis. Explicit log routing was required on Rocky Linux due to journald integration, reinforcing the importance of understanding OS-specific logging behavior.
<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 07_34_10 PM" src="https://github.com/user-attachments/assets/b16ba216-b420-4c85-9064-1c44e5239b4d" />
