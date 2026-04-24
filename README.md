_This project has been created as part of the 42 curriculum by jomunoz_

## Description

**NetPractice** is a series of practical networking exercises from the 42 curriculum designed to build a strong understanding of IP networking fundamentals.

The project consists of 10 progressive levels that simulate real-world network configuration challenges. Each level requires correctly configuring IP addresses, subnet masks, gateways, and static routes on hosts, routers, and switches to enable communication between devices according to specific goals.

The main goals of the project are:
- Master IPv4 addressing and subnetting (usable hosts, network/broadcast addresses)
- Understand the difference between direct (same subnet) and routed (different subnets) communication
- Configure static routes and default gateways to make multi-router topologies work
- Debug common issues like overlapping subnets, invalid IPs (loopback), wrong masks, missing return routes, and asymmetric routing

By completing all levels, the participant gains hands-on experience equivalent to basic network administration and troubleshooting skills.

## Instructions

NetPractice is a browser-based networking simulator provided by 42 — there is **no compilation, installation** required.

### How to work on the project

1. Download the project files from the 42 intranet:
   - Go to Projects → NetPractice
   - Download the archive (`net_practice.1.9.tgz`)
   - Extract it into the project folder
   - Execute run.sh:   ./run.sh
 
2. Complete the 10 levels:
   - Each level presents a network topology with hosts, routers, switches, and goals (e.g. "Host A must ping Host C").
   - Configure the IP addresses, subnet masks, default gateways, and static routes in the editable interface fields.
   - Click **"Check again"** after each change to see if the goals turn green (OK).
   - Use **"Get my config"** to see your current settings or reset if needed.

3. Save your progress:
   - The simulator permits saving the level with the config button.

4. Repository contents:
   - `level1.json` to `level10.json`: your final configuration files for each level
   - This README.md

If you're evaluating this project, all the work is visible in the JSON configs.


## Resources

1. Key Networking Concepts Studied

   - **TCP/IP addressing** — IPv4 addresses are 32-bit numbers (four octets) used to uniquely identify devices on a network; they include private ranges (e.g., 192.168.x.x, 10.x.x.x) and public ranges.
   - **Subnet masks** — A subnet mask is a 32-bit number (written like 255.255.255.0) that tells a computer which part of an IP address is the network and which part is the host (the individual device).
   - **Default gateway** — The IP address of the router that a host uses to send traffic outside its local subnet.
   - **Routers** — Layer 3 devices that connect different networks and forward IP packets between them based on routing tables.
   - **Switches** — Layer 2 devices that connect devices within the same network and forward Ethernet frames using MAC addresses.
   - **OSI layers** — Is a 7-step model ladder (a way to think about networks) that explains how data travels from your app all the way down to the cable and back up on the other side.
   - **Static routing** — Manually configured entries in a router’s routing table that tell it where to send packets for specific networks.

2. Classic References & Learning Materials
   - Chat GPT and Grok – Explaining overall concepts and debbugging logic.
   - YouTube: NetworkChuck – beginner-friendly subnetting/routing videos

3. AI Usage

   Chat GPT and Grok was used as a personal tutor throughout the project.  
   They helped with:
   - Explaining confusing subnet math and why certain IPs/masks failed (e.g., loopback detection, network address calculation).
   - Debugging specific level errors (e.g., "no forward way", "multiple interface match", "invalid destination IP").
   - Structuring the README (Description, Instructions, Resources sections).

All actual configurations, JSON files, and level completions were done manually by me in the simulator — AI was only used for explanations and guidance, never to generate or copy final answers.

## Submission details

   - All of the 10 exported configuration files are placed at the repository root.