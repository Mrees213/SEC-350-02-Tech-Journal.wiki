

---

# Deliverable 6 – Weekly Reflection

## Wazuh Manager & Agent Troubleshooting

This week required significantly more troubleshooting than initial configuration. While the technical steps themselves were straightforward (installing Wazuh manager, configuring auth, registering agents), the majority of the work involved diagnosing layered network and service failures across multiple systems.

---

## 1. Initial Issue – Agent Would Not Register

After installing the Wazuh agent on the jump host, the agent repeatedly failed to register with the manager. The error message:

```
ERROR: (1208): Unable to connect to the Auth service at '172.16.150.10:1515'
```

Initially, I believed this indicated a firewall block or that `wazuh-authd` was not running.

---

## 2. Service-Level Verification

On the Wazuh manager VM, I verified:

```bash
sudo /var/ossec/bin/wazuh-control status
sudo ss -tulpn | egrep '1514|1515'
```

This confirmed:

* `wazuh-authd` was running
* Port 1515 was actively listening

This ruled out a local service failure.

---

## 3. Firewall Path Verification

On fw01, I verified that the DMZ-to-MGMT rule allowed:

* TCP 1514
* TCP 1515

I confirmed commit and save were successful.

Then I ran:

```bash
tcpdump -ni eth1 tcp port 1515
```

This showed SYN packets reaching 172.16.150.10.

However, the return traffic showed:

```
Flags [R.]
```

This was a critical moment in troubleshooting.

A TCP RST means:

* The packet reached the destination
* The destination rejected the connection
* The port is not open on that host

This proved the firewall was NOT blocking traffic.

---

## 4. Root Cause Discovery – Wrong IP Address

The actual problem was subtle but critical:

I was pointing the agent to **172.16.150.10**, which turned out to be the mgmt01 workstation — not the wazuh-morgan manager.

Because mgmt01 was not running `wazuh-authd`, it correctly rejected the connection.

Once I identified the actual IP address of wazuh-morgan using:

```bash
ip addr
```

I updated:

* Agent configuration (`/var/ossec/etc/ossec.conf`)
* Enrollment command (`agent-auth`)
* Firewall destination rules

After correcting the IP address, agent registration succeeded.

---

## 5. Configuration Error Incident

During troubleshooting, I introduced a configuration syntax error in `/var/ossec/etc/ossec.conf`.

The error:

```
ERROR: Empty attribute for disconnected_time
CRITICAL: Configuration error at 'etc/ossec.conf'
```

This prevented the wazuh-manager service from starting.

This reinforced the importance of:

* Careful XML formatting
* Verifying tags are complete
* Checking logs with:

```bash
systemctl status wazuh-manager
journalctl -xeu wazuh-manager
```

After correcting the malformed `<auth>` block, the manager started successfully.

---

## 6. Key Lessons Learned

### 🔹 Firewall debugging must be layered

Using `tcpdump` was critical. It allowed me to determine:

* Traffic was not being dropped
* The connection was actively refused
* The issue was endpoint configuration, not network policy

This prevented unnecessary firewall changes.

---

### 🔹 TCP RST vs Timeout matters

A timeout implies packet filtering.
A RST implies service-level rejection.

Understanding this difference dramatically reduced troubleshooting time.

---

### 🔹 Service verification before blaming the network

Always check:

```bash
ss -tulpn
systemctl status
wazuh-control status
```

before assuming firewall issues.

---

### 🔹 Precise IP targeting in segmented networks

In a multi-VM segmented lab (DMZ, MGMT, etc.), using the wrong IP is easy and can produce misleading symptoms.

I learned to:

* Verify destination IPs carefully
* Cross-check IP assignments with `ip addr`
* Confirm listening services match expected host roles

---

## 7. Overall Reflection

This lab was less about installation and more about disciplined troubleshooting methodology.

I moved through:

1. Service verification
2. Port verification
3. Firewall verification
4. Packet capture analysis
5. Configuration validation
6. Root cause correction

Rather than guessing, I used layered validation at:

* Application level
* Service level
* Host level
* Firewall level
* Network level

This week strengthened my understanding of:

* TCP connection behavior
* Service binding vs firewall filtering
* Wazuh agent authentication process
* Debugging XML configuration failures

Although frustrating at times, this was one of the most educational labs so far because it required analytical troubleshooting instead of step-by-step replication.

---