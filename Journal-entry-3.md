Absolutely — here’s a **clean, professor-ready Tech Journal entry** you can submit as-is (or lightly tweak). It’s written in the tone SEC-350 instructors usually expect: clear, reflective, and tied directly to the lab objectives.

---

# **SEC-350 Tech Journal**

## **Lab 03 – Network Segmentation & Management Network**

### **Objective**

The goal of Lab 03 was to redesign the existing network architecture to improve security and manageability by introducing a dedicated **Management (MGMT) network**, deploying a second firewall, and replacing the legacy centralized syslog server with a **Wazuh security monitoring server**. This lab emphasized proper network segmentation, controlled administrative access, and simplified routing through dynamic routing protocols.

---

### **Initial Network State**

Prior to this lab, the network consisted of:

* A single VyOS firewall (`fw01`) handling WAN, LAN, and DMZ traffic
<img width="1536" height="1024" alt="ChatGPT Image Feb 4, 2026, 12_01_40 PM" src="https://github.com/user-attachments/assets/230a90fb-5b69-4aee-8556-b501d701e651" />

* A centralized syslog server (`log01`) in the DMZ
* Administrative access originating from the LAN
* NAT applied at the WAN boundary only

While functional, this design mixed administrative traffic with user traffic and created unnecessary exposure for management systems.

---

### **Design Changes Implemented**

To address these issues, the following architectural changes were made:

1. **Introduction of a Dedicated MGMT Network**

   * Created a new subnet: **172.16.200.0/28**
   * Reserved exclusively for management and security infrastructure
   * Removed management services from the general LAN

2. **Deployment of a Second Firewall (fw-mgmt)**

   * Installed a second VyOS firewall to separate the LAN from the MGMT network
   * Interface configuration:

     * LAN side: `172.16.150.3/24`
     * MGMT side: `172.16.200.2/28`
   * This firewall ensures that only explicitly permitted traffic can reach management systems

3. **Dynamic Routing with RIP**

   * Enabled RIP between `fw01` and `fw-mgmt`
   * Allowed both firewalls to dynamically learn each other’s connected networks
   * Eliminated the need for static routes or double NAT between internal segments

4. **Replacement of log01 with Wazuh**

   * Decommissioned the legacy `log01` syslog server
   * Deployed **Wazuh** in the MGMT network at `172.16.200.10`
   * Wazuh will later be used for host-based security monitoring and log ingestion

5. **Updated NAT Configuration**

   * NAT continues to occur only at `fw01` (WAN boundary)
   * Added a new NAT source rule to allow **MGMT → WAN** traffic
   * This allows Wazuh and management systems to reach external resources without exposing them directly

6. **Controlled Administrative Access**

   * Administrative workstation (`mgmt01`) remains in the LAN
   * SSH key-based access is used to connect from `mgmt01` to Wazuh
   * Management traffic no longer traverses the DMZ or WAN directly

---

### **Updated Network Diagram**

The network diagram was updated to reflect:

* The new MGMT subnet and firewall
* Removal of the syslog server and logging flows
* RIP routing between firewalls
* SSH-based administrative access paths
* Clear NAT boundaries at the WAN edge

This updated diagram accurately represents the Lab 03 topology and aligns with the implemented configuration.

---

### **Observations & Lessons Learned**

* Proper network segmentation significantly reduces the attack surface for critical management systems.
* Introducing a second firewall improves security without adding excessive complexity when dynamic routing is used.
* YAML-based network configuration (netplan) is highly sensitive to indentation and syntax, requiring careful validation.
* RIP simplifies internal routing and improves visibility compared to static routes in segmented environments.
* Separating management traffic from user traffic is a best practice that scales well for enterprise environments.

---

### **Conclusion**

Lab 03 successfully transitioned the network from a flat administrative model to a segmented, security-focused architecture. The addition of a management firewall and MGMT network provides a strong foundation for future labs involving monitoring, logging, and security analytics with Wazuh. This design more closely resembles real-world enterprise environments and reinforces the importance of layered network defenses.

--