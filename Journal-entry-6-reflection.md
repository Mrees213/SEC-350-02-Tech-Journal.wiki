
<img width="1536" height="1024" alt="ChatGPT Image Feb 20, 2026, 08_59_18 PM" src="https://github.com/user-attachments/assets/10289dba-c4bf-4633-8de4-fefc994cf78b" />

---

# Deliverable 7 – Export VyOS Configurations (fw01 & fw-mgmt)

This deliverable proves:

* Firewall zones exist
* Rules exist
* RIP (if configured) exists
* NAT exists (if applicable)
* Services are configured properly
* Config is saved persistently

---

# PART 1 — Export Configuration on fw01

SSH into **fw01**

```bash
ssh vyos@<fw01-ip>
```

Enter configuration mode:

```bash
configure
```

Now export the full config:

```bash
show configuration commands
```

This prints the entire running config in command format.

---

### Now save it to a file

Still in configure mode:

```bash
run show configuration commands > /home/vyos/fw01-week4-config.txt
```

Exit config mode:

```bash
exit
```

---

### Copy it off the firewall

From your jump box:

```bash
scp vyos@<fw01-ip>:/home/vyos/fw01-week4-config.txt .
```

That copies it locally.

---

# PART 2 — Repeat for fw-mgmt

SSH into fw-mgmt:

```bash
ssh vyos@<fw-mgmt-ip>
```

Then:

```bash
configure
run show configuration commands > /home/vyos/fw-mgmt-week4-config.txt
exit
```

Then SCP it off:

```bash
scp vyos@<fw-mgmt-ip>:/home/vyos/fw-mgmt-week4-config.txt .
```

---

# PART 3 — Verify Save

On both firewalls, confirm config is saved:

```bash
show configuration
```

and:

```bash
show system commit
```

Also make sure you ran:

```bash
save
```

inside configure mode earlier in the lab.

If you didn't — DO IT NOW.

---

# What Your Professor Is Looking For

When they open the file, they should see things like:

```
set firewall zone MGMT
set firewall zone DMZ
set firewall ipv4 name DMZ-to-MGMT rule 30 action accept
set firewall ipv4 name DMZ-to-MGMT rule 30 destination port 1514
set firewall ipv4 name DMZ-to-MGMT rule 30 destination port 1515
set protocols rip interface ethX
set nat source rule ...
```

If they see those lines — you’re good.

---

# What Screenshot to Take

Take one screenshot showing:

```
show configuration commands
```

on each firewall.

This proves:

* You configured it
* It exists
* It’s saved

---

# Tech Journal Entry (Paste This)

## Deliverable 7 – VyOS Configuration Export

This week I exported the running configurations from both fw01 and fw-mgmt to preserve the state of the firewall rules and routing configuration.

Using:

```
show configuration commands
```

I generated the full command-based configuration output and redirected it to text files stored in `/home/vyos/`.

I then securely copied these files off the firewall using SCP.

This ensures:

* My firewall zones are preserved
* All rule definitions are documented
* RIP configuration is saved
* NAT rules (if configured) are retained
* The configuration can be re-applied if the VM is rebuilt

This export process reinforces proper change management and configuration backup practices, which are critical in enterprise environments.
