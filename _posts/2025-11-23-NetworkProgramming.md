---
title: Network Programming
date: 2026-09-25 21:31:00 +/-0530
categories: [Infra]
tags: [kubernetes,network]     # TAG names should always be lowercase
math: true
---
## Server:

https://www.youtube.com/watch?v=ws2uptjZwmA&list=PLZIwlOSv75K7jXcVABdIo3wyKp5NwXKlW&index=2

1. Create the socket(file_descriptor)
2. bind the socket to socket_fd, ipAndPort, addrlen
3. listen
   the process of converting an unconnected socket into a passive socket

4. Accept
   transition of connection request from listen() method to an actual socket


## Client
1. Create the socket(file_descriptor)
2. Connect


### Kube-proxy
- watching Services and EndpointSlices, programming the kernel. Three modes (ipvs-deprecated, iptables, nftables)
iptables is fine up to a few hundred Services. Above ~1000 Services, watch your kube-proxy sync metrics. For very large clusters, evaluate nftables.


## What are chains in iptables?

In Every chain, there is a default policy. The default policy is the action taken if no rules match. The default policy can be ACCEPT, DROP, or REJECT.
Chains live inside tables (such as filter, nat, mangle, and raw), and different tables use different chains depending on what they do:
• INPUT: Handles packets coming into and destined for the local machine.
• OUTPUT: Handles packets created locally and leaving the machine.
• FORWARD: Handles packets passing through the machine to another destination (like when the Linux box acts as a router).
• PREROUTING: Runs on incoming packets before routing decisions are made (used in tables like nat and mangle).
• POSTROUTING: Runs on packets just before they leave the network interface, after routing decisions (used in tables like nat and mangle).

Not every table uses every chain. Here’s the relationship:

Table        Chains Available
─────────────────────────────────────────
raw          PREROUTING, OUTPUT
mangle       PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING
nat          PREROUTING, INPUT, OUTPUT, POSTROUTING
filter       INPUT, FORWARD, OUTPUT


Tables are processed in order: raw → mangle → nat → filter


  listen                INCOMING PACKET
                                │
                                ▼
                    ┌───────────────────────┐
                    │      PREROUTING       │
                    │  (raw → mangle → nat) │
                    └───────────┬───────────┘
                                │
                                ▼
                        ┌───────────────┐
                        │    ROUTING    │
                        │   DECISION    │
                        └───────┬───────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
              ▼ (for local)                       ▼ (forward)
    ┌─────────────────┐                 ┌─────────────────┐
    │      INPUT      │                 │     FORWARD     │
    │(mangle → filter)│                 │(mangle → filter)│
    └────────┬────────┘                 └────────┬────────┘
             │                                   │
             ▼                                   │
    ┌─────────────────┐                          │
    │  Local Process  │                          │
    │  (e.g., sshd,   │                          │
    │  nginx, curl)   │                          │
    └────────┬────────┘                          │
             │                                   │
             │ (generates response               │
             │  or new connection)               │
             ▼                                   │
    ┌─────────────────┐                          │
    │     OUTPUT      │                          │
    │(raw → mangle →  │                          │
    │  nat → filter)  │                          │
    └────────┬────────┘                          │
             │                                   │
             ▼                                   │
       Routing Decision                          │
             │                                   │
             └───────────────┬───────────────────┘
                             │
                             ▼
              ┌───────────────────────┐
              │      POSTROUTING      │
              │    (mangle → nat)     │
              └───────────┬───────────┘
                          │
                          ▼
                   OUTGOING PACKET

## What are rules in iptables?
every rules there is a target as well. `ACCEPT`, `DROP`, `REJECT`, `LOG`, `DNAT`, `SNAT`, `MASQUERADE` are the targets. The rules are processed in order, and the first matching rule is applied.


`iptables -nvL --line-numbers` to list all the rules
`iptables -F` to flush all the rules
process to starting something simple
```
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P CHAIN DROP


```

arptable rule to filter out the packets from the loopback address
arptables -L -n -v
List of rules in filter table by default with (-L )
```
>>> arptables -L -n -v
Chain INPUT (policy ACCEPT 5091K packets, 231M bytes)
-j DROP -i enp1s0 -o * -s 127.0.0.0/8 , pcnt=0 -- bcnt=0

Chain OUTPUT (policy ACCEPT 173K packets, 7273K bytes)

Chain FORWARD (0 references)
```

