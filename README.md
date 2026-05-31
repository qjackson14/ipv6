<p align="center">


<h2>Video Demonstration</h2>

- ### [YouTube: Day 31 Lab: IPv6 Configuration](https://www.youtube.com/watch?v=rEKDwKV--cw)

<h2>Environments and Technologies Used</h2>

- Jeremy's IT Lab Youtube Channel
- Cisco Packet Tracer
  

  
<h2>Operating Systems Used </h2>

- Cisco IOS


<h2>Step-by-Step</h2>

<b>🔹 Step 1 — Enable IPv6 Routing (IMPORTANT)</b>

This is required for IPv6 communication between networks.

On R1:

ENABLE

CONF T

IPV6 UNICAST-ROUTING

<b>🔹 Step 2 — Configure IPv6 Addresses on R1 Interfaces</b>

On R1:

ENABLE

CONF T

INTERFACE G0/0

IPV6 ADDRESS 2001:DB8:0:1::1/64

INTERFACE G0/1

IPV6 ADDRESS 2001:DB8:0:2::1/64

INTERFACE G0/2

IPV6 ADDRESS 2001:DB8:0:3::1/64

⚠️ No no shutdown needed (interfaces already up from IPv4 config)

<b>🔹 Step 3 — Verify IPv6 Interface Configuration</b>

On R1:

DO SHOW IPV6 INTERFACE BRIEF

✔️ Confirm:

All interfaces have correct IPv6 addresses

Link-local addresses (FE80::) are automatically assigned

<b>🔹 Step 4 — Configure IPv6 on PCs</b>

🖥️ PC1

IPv6 Address: 2001:DB8:0:1::2

Prefix Length: /64

Default Gateway: 2001:DB8:0:1::1

🖥️ PC2

IPv6 Address: 2001:DB8:0:2::2

Prefix Length: /64

Default Gateway: 2001:DB8:0:2::1

🖥️ PC3

IPv6 Address: 2001:DB8:0:3::2

Prefix Length: /64

Default Gateway: 2001:DB8:0:3::1

<b>🔹 Step 5 — Test Connectivity (Before Fix)</b>

From PC1:

PING 2001:DB8:0:1::1   # Gateway → SHOULD WORK

PING 2001:DB8:0:2::1   # Other R1 interface → SHOULD WORK

PING 2001:DB8:0:2::2   # PC2 → WILL FAIL (before Step 1)

From PC2:

PING 2001:DB8:0:2::1   # Gateway → SHOULD WORK

PING 2001:DB8:0:1::1   # Other interface → SHOULD WORK

PING 2001:DB8:0:1::2   # PC1 → WILL FAIL (before Step 1)

<b>🔹 Step 6 — Fix Issue (Enable Routing)</b>

If PC-to-PC ping fails, go back and run:

IPV6 UNICAST-ROUTING

<b>🔹 Step 7 — Test Connectivity Again</b>

From PC1:

PING 2001:DB8:0:2::2   # PC2 → SHOULD WORK NOW

✔️ IPv6 routing is now working

<b>🔹 Step 8 — Verify Dual-Stack (IPv4 + IPv6)</b>

Test IPv4 still works:

PING 192.168.2.2

✔️ Confirms:

IPv4 ✅

IPv6 ✅

Dual-stack network working
