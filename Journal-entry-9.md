# 🧪 TECH JOURNAL — LAB 10: Windows Logging & Wazuh Agents

## 🔹 Objective

The objective of this lab was to deploy Active Directory Domain Services (ADDS), join a workstation to the domain, install Wazuh agents on both LAN and MGMT systems, and verify logging events through the Wazuh platform.

---

## 🔹 Firewall Changes for Domain Join

To allow `wks1` (LAN) to join the domain hosted on `mgmt02` (MGMT), multiple ports had to be opened on the VyOS firewall between the LAN and MGMT networks.

### Required TCP Ports:

* 53 (DNS)
* 88 (Kerberos)
* 135 (RPC)
* 139 (NetBIOS)
* 389 (LDAP)
* 445 (SMB)
* 464 (Kerberos password)
* 636 (LDAPS)
* 3268 (Global Catalog)
* 49152–65535 (Dynamic RPC range)

### Required UDP Ports:

* 53 (DNS)
* 88 (Kerberos)
* 123 (NTP)
* 137–138 (NetBIOS)

A VyOS **port-group** named `AD-PORTS` was created to simplify management. A firewall rule was then configured to allow LAN-to-MGMT traffic using this port group and targeting the MGMT host (`172.16.200.11`).

---

## 🔹 DNS Configuration

Proper DNS configuration was critical for domain functionality:

* `mgmt02` was configured to use itself as the DNS server.
* `wks1` was configured to use `172.16.200.11` (mgmt02) as its DNS server.

This allowed `wks1` to resolve the domain (`morgan.local`) and successfully join the domain.

---

## 🔹 Wazuh Agent Installation

### On wks1 (LAN system):

* The Wazuh agent `.msi` installer was downloaded using PowerShell.
* The agent was installed using:

  ```powershell
  msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10"
  ```
* The service was started and successfully registered with the Wazuh manager.

### On mgmt02 (MGMT system):

* Since mgmt02 did not have internet access, the installer was transferred manually from wks1 using a Windows file share (`\\<wks1-IP>`).
* The agent was installed using the same MSI installer.
* Initial attempts failed due to the agent service stopping immediately after startup.

---

## 🔹 Troubleshooting Issues

### Issue 1 — Wazuh Service Would Not Start (mgmt02)

* The `wazuhsvc` service remained in a stopped state.
* Root cause: incomplete or failed registration with the Wazuh manager.

### Resolution:

* Reinstalled the agent using both manager and registration server variables:

  ```powershell
  msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10" WAZUH_REGISTRATION_SERVER="172.16.200.10"
  ```
* This ensured automatic enrollment without needing `agent-auth.exe`.

---

### Issue 2 — Confusion Between Installer and Installed Files

* Attempted to `cd` into `wazuh-agent.msi`, which caused errors.
* Learned that `.msi` files are installers, not directories.

---

### Issue 3 — PowerShell Command Errors

* Initial install command failed due to combining multiple commands incorrectly.
* Resolved by separating commands or using semicolons properly.

---

### Issue 4 — Path Errors for Agent Files

* System returned “path not found” when attempting to access `ossec-agent` directory.
* Required verifying actual installation path using PowerShell search commands.

---

## 🔹 Verification Steps

* Confirmed service installation:

  ```powershell
  Get-Service wazuhsvc
  ```

* Confirmed network connectivity:

  ```powershell
  Test-NetConnection 172.16.200.10 -Port 1515
  ```

* Verified agents appeared in Wazuh dashboard:

  * `wks1-morgan`
  * `mgmt02`

---

## 🔹 Key Takeaways

* Active Directory heavily depends on proper DNS configuration.
* Firewall rules must allow a wide range of ports for domain services.
* Wazuh agents require both installation and successful registration to function.
* MGMT network restrictions require manual file transfer techniques.
* PowerShell command structure and syntax must be precise to avoid execution errors.

---

## 🔹 Conclusion

The lab successfully demonstrated the integration of Active Directory and centralized logging using Wazuh. Both systems were deployed across segmented networks, requiring careful firewall configuration, DNS setup, and troubleshooting. The final result was a fully functioning domain with both systems reporting logs to the Wazuh manager.
