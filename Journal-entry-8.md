
````markdown
# Lab 9.1 – Ad Hoc VPN with SSH

## Objective

Use **SSH local port forwarding** from **traveler** to **jump** so that **RDP traffic** is securely tunneled through the jump host and redirected to **mgmt02**. The end result is that Remote Desktop is opened on `traveler`, but the connection actually reaches `mgmt02` through an SSH tunnel. :contentReference[oaicite:1]{index=1}

---

## Network Flow

The traffic path for this lab is:

```text
traveler --> SSH --> jump --> mgmt02:3389
````

From the user’s perspective on `traveler`, the RDP client connects to a **local port** such as:

```text
127.0.0.1:13389
```

That local port is forwarded through SSH to:

```text
mgmt02:3389
```

---

## Requirements

Before building the tunnel, the following must already be in place:

* **RDP enabled on mgmt02**
* **A named local administrator account created on mgmt02**
* **Firewall rules allowing the required traffic**
* **Traveler able to SSH to jump**
* **Jump able to reach mgmt02 on TCP 3389** 

---

## Step 1 – Enable RDP on mgmt02

On `mgmt02`, enable Remote Desktop.

### GUI method

1. Open **Settings**
2. Go to **System**
3. Open **Remote Desktop**
4. Turn **Remote Desktop** on

### Verify Windows Firewall allows RDP

Open **PowerShell as Administrator** on `mgmt02` and run:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

This ensures the host is allowed to accept inbound RDP connections.

---

## Step 2 – Create a Local Administrator Account on mgmt02

If a named local administrator account does not already exist, create one.

### Example using Command Prompt or PowerShell

```powershell
net user MorganAdmin P@ssw0rd! /add
net localgroup Administrators MorganAdmin /add
```

### Notes

* Replace `MorganAdmin` with the username you actually created
* Replace the password with your chosen password
* This account will be used for the RDP login

---

## Step 3 – Configure Firewall Rules on fw01

Two access paths are required for this lab:

1. **DMZ -> LAN** for SSH from `traveler` to `jump`
2. **LAN -> MGMT** for RDP from `jump` to `mgmt02` 

---

### 3A. Allow SSH from Traveler to Jump

Example VyOS rule:

```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 10 destination address <jump_ip>
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 22
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Allow SSH from traveler to jump'
commit
save
```

If your instructor wants tighter filtering, also specify the source address for `traveler`.

---

### 3B. Allow RDP from Jump to mgmt02

Example VyOS rule:

```bash
configure
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 10 source address <jump_ip>
set firewall ipv4 name LAN-to-MGMT rule 10 destination address <mgmt02_ip>
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 3389
set firewall ipv4 name LAN-to-MGMT rule 10 description 'Allow RDP from jump to mgmt02'
commit
save
```

---

## Step 4 – Verify Connectivity Before Tunneling

Before creating the SSH tunnel, verify both required legs work.

### From traveler, test SSH to jump

```powershell
ssh <username>@<jump_ip>
```

If this succeeds, the `DMZ -> LAN` rule is likely correct.

### From jump, test access to mgmt02:3389

On the jump box, test whether `mgmt02` is reachable on the RDP port.

Example on Linux:

```bash
nc -zv <mgmt02_ip> 3389
```

If this succeeds, the `LAN -> MGMT` rule is likely correct.

---

## Step 5 – Create the SSH Tunnel from Traveler

On `traveler`, open **PowerShell** and run:

```powershell
ssh -L 13389:<mgmt02_ip>:3389 <username>@<jump_ip>
```

### Example

```powershell
ssh -L 13389:172.16.200.10:3389 student@172.16.100.5
```

### Command breakdown

* `ssh` = start an SSH session
* `-L` = local port forwarding
* `13389` = local port opened on traveler
* `<mgmt02_ip>:3389` = destination host and RDP port
* `<username>@<jump_ip>` = SSH login to the jump host

### What this does

Any connection made on `traveler` to:

```text
127.0.0.1:13389
```

will be carried through the SSH session to `jump`, then forwarded to:

```text
<mgmt02_ip>:3389
```

> Important: Keep the SSH window open. Closing it will immediately tear down the tunnel.

---

## Step 6 – Connect with Remote Desktop Through the Tunnel

On `traveler`:

1. Press `Win + R`
2. Type:

```text
mstsc
```

3. In the **Computer** field, enter:

```text
127.0.0.1:13389
```

4. Click **Connect**
5. Log in using the local administrator account created on `mgmt02`

### Example username formats

```text
.\MorganAdmin
```

or

```text
mgmt02\MorganAdmin
```

If the tunnel is working correctly, the Remote Desktop session will open on `mgmt02`.

---

## Step 7 – Verify the Destination System

Once connected through RDP, open **Command Prompt** on `mgmt02` and run:

```cmd
hostname
```

Expected output:

```text
mgmt02
```

This confirms the RDP session reached the intended system.

---

## Deliverable Documentation

The lab deliverable requires a **short Google Drive video** showing:

* The successful **SSH command** on `traveler`
* The successful **RDP connection**
* The connection being redirected to `mgmt02` through the SSH tunnel 

### Recommended video flow

1. Start on `traveler`
2. Show the SSH command:

   ```powershell
   ssh -L 13389:<mgmt02_ip>:3389 <username>@<jump_ip>
   ```
3. Show the SSH session successfully connect to `jump`
4. Open Remote Desktop (`mstsc`)
5. Connect to:

   ```text
   127.0.0.1:13389
   ```
6. Log in
7. Run `hostname` on the remote system to prove it is `mgmt02`

---

## Why This Method Is Used

This technique is commonly used to securely access internal Windows systems through an **SSH jump box** without exposing RDP directly across the network. The SSH tunnel acts like an ad hoc VPN path for the RDP session. 

Benefits include:

* No direct exposure of RDP to the originating network
* Access control through the jump host
* Encrypted transport for the forwarded connection
* A widely used administrative access pattern in segmented environments

---

## Troubleshooting

### Problem: SSH connects, but RDP does not open

Possible causes:

* `jump` cannot reach `mgmt02:3389`
* Firewall rule `LAN -> MGMT` is missing
* RDP is not enabled on `mgmt02`
* Windows Firewall on `mgmt02` is blocking RDP

### Problem: RDP prompt appears but login fails

Possible causes:

* Wrong username format
* Account not in the Administrators group
* Wrong password
* RDP rights not assigned to the user

### Problem: Tunnel command fails

Possible causes:

* Wrong jump IP
* Wrong SSH username
* `traveler` cannot reach `jump`
* `DMZ -> LAN` SSH rule missing

### Problem: Tunnel closes unexpectedly

Cause:

* The SSH window was closed
* The SSH session disconnected

---

## Summary

This lab was completed by enabling RDP on `mgmt02`, creating a named local administrator account, allowing the necessary firewall paths from `traveler` to `jump` and from `jump` to `mgmt02`, then creating an SSH local port forwarding tunnel on `traveler` with a command in the form:

```powershell
ssh -L 13389:<mgmt02_ip>:3389 <username>@<jump_ip>
```

Remote Desktop was then opened on `traveler` and connected to:

```text
127.0.0.1:13389
```

which successfully forwarded the session through the jump host to `mgmt02`. 

```