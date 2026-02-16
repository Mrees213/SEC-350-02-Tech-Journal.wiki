
---

---

# 🎯 Deliverable 13 – Weekly Technical Reflection

**Week 4 – Firewalls, Routing & Traffic Control**

---

## Overview

This week focused on implementing enterprise-style traffic control using VyOS.
The lab built on prior routing and segmentation work and introduced zone-based firewalling between WAN, LAN, DMZ, and MGMT networks.

The major learning objective was understanding how routing, stateful firewalls, and logging interact in real infrastructure.

---

---

## Updating VyOS

Before major configuration, I ensured both firewalls were operating correctly and saved snapshots.
Throughout the lab I repeatedly used:

```
commit
save
```

to prevent losing progress and to create stable restore points.

I also learned how dangerous uncommitted changes can be and saw VyOS warnings when attempting to exit configuration mode.

---

---

## Configuring RIP

RIP allowed dynamic learning of internal routes between routers and firewalls.

This meant I did not need to manually define static routes for each remote network.
I verified RIP operation with:

```
show ip route
```

and confirmed networks appeared with the `R` code.

This step helped me understand how routing must exist **before** firewall policy can ever work.

If the path does not exist → the firewall is irrelevant.

---

---

## Firewall Zone Creation

A major concept this week was zone-based policy.

Instead of filtering by interface alone, traffic is evaluated by:

```
FROM zone → TO zone
```

For example:

```
LAN → DMZ
MGMT → LAN
WAN → DMZ
```

I created zones and assigned interfaces appropriately.

A critical troubleshooting moment occurred when I realized my zones were reversed.
The firewall logs clearly showed the wrong ruleset name, which revealed the misconfiguration.

After correcting membership, traffic began matching the expected policies.

This was one of the biggest learning breakthroughs of the week.

---

---

## Firewall Rule Creation

Rules followed a layered security model:

1. Allow established/related return traffic
2. Allow specific required services
3. Default drop everything else

Examples implemented:

* HTTP from LAN to web01
* SSH from MGMT to DMZ
* Wazuh agent traffic on ports 1514/1515
* LAN users allowed to initiate WAN browsing

I learned that forgetting return rules causes one-way communication failures.

---

---

## Debugging Firewall Blocks

This was the most educational portion of the lab.

I used:

```
tail -f /var/log/messages
```

to observe real-time drops.

From log messages I could determine:

* source
* destination
* protocol
* port
* which firewall name blocked it

Instead of guessing, I let the firewall tell me the truth.

Key discoveries included:

✔ zones reversed
✔ rule missing
✔ traffic matching default drop
✔ incorrect gateway
✔ duplicate default routes on Linux

Understanding how to read these logs made troubleshooting systematic instead of random.

---

---

## Traffic Validation

After rules were corrected I verified functionality by demonstrating:

* LAN clients browsing DMZ
* MGMT initiating SSH
* successful Wazuh alert generation
* WAN traffic denied when not explicitly allowed

These tests proved segmentation was working.

---

---

## Wazuh Integration

By intentionally generating failed SSH attempts, I confirmed events traveled from:

```
endpoint → agent → server → dashboard
```

This showed the relationship between firewall allowances and security monitoring.

---

---

## Exporting Configurations

To capture final state I used:

```
show configuration commands
```

on both fw01 and fw-mgmt.

These exports act as reproducible infrastructure documentation and disaster recovery material.

---

---

## Key Lessons Learned

This week transformed my understanding of networking:

* routing must work first
* zones determine rule direction
* stateful return traffic is critical
* logs are the ultimate authority
* small mistakes cascade into large failures
* structured troubleshooting saves time

I now better understand how enterprise firewalls are deployed and validated.

---

---

## References

VyOS Project. (n.d.). *Zone-based firewall documentation*.
[https://docs.vyos.io/](https://docs.vyos.io/)

Wazuh. (n.d.). *Wazuh documentation*.
[https://documentation.wazuh.com/](https://documentation.wazuh.com/)

---

