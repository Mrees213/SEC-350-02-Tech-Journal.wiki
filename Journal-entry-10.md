# Zeek Lab – Deliverable 8: Tech Journal

## 📌 Overview
This lab focused on deploying Zeek and analyzing network traffic using packet captures. The goal was to capture real network traffic, process it with Zeek, and examine logs such as DNS, HTTP, SSH, and RDP.

---

## ⚙️ Netplan Configuration (Zeek Host)

```yaml
# Replace this with your actual output
# Run: cat /etc/netplan/*.yaml

network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens18:
      addresses:
        - 172.16.50.6/29
    ens19:
      addresses:
        - 172.16.200.13/28# Replace this with your actual output
# Run: show configuration commands

# Example structure:
set interfaces ethernet eth0 address '10.0.17.x/24'
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth2 address '172.16.50.2/29'

set firewall zone LAN
set firewall zone DMZ
set firewall zone WAN

set firewall zone LAN interface 'eth1'
set firewall zone DMZ interface 'eth2'
set firewall zone WAN interface 'eth0'

set firewall zone WAN from DMZ firewall name 'DMZ-TO-WAN'
set firewall zone LAN from DMZ firewall name 'DMZ-TO-LAN'

set nat source rule 20 source address '172.16.50.0/29'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 translation address 'masquerade'🧠 Reflection

This lab focused on deploying Zeek and using it to analyze network traffic through offline packet captures. One of the main things I learned was how important correct network configuration is before even getting to the actual tool. I ran into multiple issues with routing, firewall rules, and connectivity between the DMZ and LAN networks, which prevented traffic from reaching Zeek initially.

After troubleshooting, I realized that the firewall and routing rules on edge01 were the biggest factors affecting whether traffic could be captured and analyzed. Once I fixed those, I was able to successfully capture DNS, HTTP, SSH, and RDP traffic and process it with Zeek. It was interesting to see how Zeek could still extract useful metadata from encrypted protocols like SSH and RDP.

Another key takeaway was understanding that where you capture traffic matters. Capturing on the wrong interface resulted in zero packets, which helped reinforce how traffic flows through different network segments. Switching to the correct interface allowed Zeek to properly generate logs.

Overall, this lab helped me better understand network visibility, packet capture workflows, and how security tools like Zeek are used for monitoring and threat detection.

🧾 Additional Notes
DNS traffic was captured and analyzed using dns.log
HTTP traffic required using a non-HTTPS site (e.g., http://neverssl.com
)
SSH and RDP logs demonstrated that Zeek can detect encrypted session metadata
Proper firewall and routing configuration were critical for successful traffic capture

---

# 🔥 IMPORTANT (don’t skip this)

Before submitting:

👉 Replace BOTH sections with your real outputs:

### 1.
```bash
cat /etc/netplan/*.yaml
2.
show configuration commands
<img width="1536" height="1024" alt="3eda8faa-498c-48e1-b69d-72331495c187" src="https://github.com/user-attachments/assets/7ecdbde8-f7ae-4bda-8c04-34f775345a97" />
