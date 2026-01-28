<html>
<body>

---

# **SEC350 Tech Journal – Logging, Time Configuration, and Secure Administration**

---

## **Deliverable 9 – Time Settings for Operating System Logs**

### **Purpose**

Accurate timestamps are critical for log correlation, incident response, and forensic analysis. This section documents how time settings are configured and enhanced on **Xubuntu** and **Rocky Linux** systems to ensure logs contain reliable, consistent timestamp data.

---

### **Xubuntu (Ubuntu-based Systems)**

#### **Time Configuration**

Xubuntu uses `systemd-timesyncd` or `chrony` for time synchronization.

**Check current time and sync status**

```bash
timedatectl
```

**Enable NTP**

```bash
sudo timedatectl set-ntp true
```

**Set timezone**

```bash
sudo timedatectl set-timezone America/New_York
```

#### **Log Timestamp Enhancement**

Xubuntu logs via `journald` and `rsyslog`. Journald stores timestamps in UTC internally and displays them based on system timezone.

To persist and enhance logs:

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

To ensure rsyslog includes precise timestamps, confirm `/etc/rsyslog.conf` includes:

```conf
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

---

### **Rocky Linux (RHEL-based Systems)**

#### **Time Configuration**

Rocky Linux typically uses **chronyd**.

**Check status**

```bash
timedatectl
chronyc tracking
```

**Enable and start chrony**

```bash
sudo systemctl enable chronyd --now
```

**Set timezone**

```bash
sudo timedatectl set-timezone America/New_York
```

#### **Log Timestamp Enhancement**

Rsyslog uses high-precision timestamps by default but can be customized.

Example enhanced template:

```conf
template(name="PreciseTime" type="string"
 string="%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag%%msg%\n")
```

---

### **Reference**

* [https://www.freedesktop.org/software/systemd/man/timedatectl.html](https://www.freedesktop.org/software/systemd/man/timedatectl.html)
* [https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/assembly_configuring-time-synchronization_configuring-basic-system-settings](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/assembly_configuring-time-synchronization_configuring-basic-system-settings)

---

## **Deliverable 10 – Secure Administration and Authentication Logging**

---

### **Changing a VyOS Password**

**Enter configuration mode**

```bash
configure
```

**Set password**

```bash
set system login user vyos authentication plaintext-password
```

**Commit and save**

```bash
commit
save
exit
```

---

### **SSH Key-Based Authentication (Mgmt01 → Web01 / Log01)**

#### **Generate SSH Key on Mgmt01**

```bash
ssh-keygen -t ed25519
```

#### **Copy Key to Target System**

```bash
ssh-copy-id user@web01-morgan
```

or

```bash
ssh-copy-id user@log01-morgan
```

#### **Verify Passwordless Login**

```bash
ssh user@web01-morgan
```

This enables secure, passwordless authentication and reduces brute-force attack risk.

---

### **Logging `authpriv` Messages on Linux**

Authentication events (failed logins, sudo usage, SSH attempts) are logged using the `authpriv` facility.

Ensure `/etc/rsyslog.conf` contains:

```conf
authpriv.*    /var/log/secure
```

Restart rsyslog:

```bash
sudo systemctl restart rsyslog
```

---

### **Rsyslog Drop-In Configuration (Log01 Server)**

A drop-in file was created at:

```
/etc/rsyslog.d/03-sec350.conf
```

Key features:

* Listens on UDP port 514
* Uses dynamic file paths
* Automatically creates directories per host

```conf
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")

template(name="DynFile" type="string"
 string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log")

ruleset(name="RemoteDevice") {
 action(type="omfile" dynaFile="DynFile" createDirs="on")
}
```

---

### **Web01 Client – Forwarding Authentication Events**

On **Web01**, authentication logs are forwarded by adding:

```conf
authpriv.*    @log01-morgan:514
```

This ensures failed SSH attempts, sudo usage, and login events are centrally collected.

Restart rsyslog:

```bash
sudo systemctl restart rsyslog
```

---

### **Forwarding Authentication Events from VyOS**

VyOS supports remote syslog forwarding.

```bash
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
```

This forwards authentication-related firewall and login events to Log01.

---

## **Reflections & Observations**

* The largest challenge was **rsyslog rule precedence**, where default rules overrode custom drop-in configurations.
* Directory creation did not occur until `createDirs="on"` was explicitly set.
* Authentication logs required both **client-side forwarding** and **server-side ruleset matching**.
* Time synchronization is foundational—without accurate timestamps, centralized logging loses forensic value.
* SSH key authentication significantly reduced log noise from failed password attempts.

---

### ✅ **Outcome**
<img width="1536" height="1024" alt="bcf38366-4be4-49b5-8b5b-91b5c4319d32" src="https://github.com/user-attachments/assets/2af8d49d-e34a-4cc3-b5a7-eb65025acc16" />

Centralized logging, secure authentication, and accurate timestamps were successfully implemented across Xubuntu, Rocky Linux, and VyOS systems, meeting all lab objectives.

---