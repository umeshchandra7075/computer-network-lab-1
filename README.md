# Computer Network Lab — Experiment 1

### Identification of Network Hardware and Network Troubleshooting

This project documents the identification of standard network hardware and the use of Windows network configuration and diagnostic commands for basic connectivity troubleshooting in a small office network. It contains a 27-slide presentation and a record of Command Prompt results captured on the author's own Windows system.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Aim](#aim)
3. [Learning Objectives](#learning-objectives)
4. [Hardware Studied](#hardware-studied)
5. [Command Reference](#command-reference)
6. [Observed Results](#observed-results)
7. [Presentation Structure](#presentation-structure)
8. [Repository Contents](#repository-contents)
9. [Design and Typography](#design-and-typography)
10. [Author](#author)
11. [Image Credits](#image-credits)

---

## Project Overview

Experiment 1 covers the identification of standard networking hardware, basic networking concepts, Windows network configuration, network diagnostic commands, connectivity testing, and basic troubleshooting. The accompanying presentation documents real Command Prompt results captured during the experiment.

The command outputs shown in the presentation are actual observations from the author's system. The command reference in this README describes the purpose of each command separately, so theoretical command descriptions are clearly distinguished from the observed results.

## Aim

To identify standard network hardware components such as NICs, switches, routers and cables, and to use network configuration and diagnostic commands to troubleshoot connectivity issues in a small office network.

## Learning Objectives

1. Identify the functions of a NIC, switch, router and Ethernet cable.
2. View the IP configuration of a Windows computer.
3. Use basic network configuration and diagnostic commands.
4. Test connectivity and identify common network problems.

## Hardware Studied

| Component | Role in a Small Office LAN | OSI Layer |
|---|---|---|
| NIC (Network Interface Card) | Gives a device a wired or wireless network interface and a unique MAC address | Layers 1–2 |
| Network Switch | Connects devices on the same LAN and forwards frames by MAC address | Layer 2 |
| Router | Connects the LAN to other networks, usually the default gateway to the Internet | Layer 3 |
| Ethernet Cable (Cat5e / Cat6) | Physical twisted-pair medium carrying data between devices, using RJ45 connectors | Layer 1 |

## Command Reference

| Command | Purpose |
|---|---|
| `ipconfig` | Displays basic IP configuration of all adapters. |
| `ipconfig /all` | Displays detailed adapter configuration, including MAC, DHCP, DNS, gateway and lease information. |
| `ping` | Tests reachability using ICMP echo requests; without a target, it prints usage and options. |
| `ping 127.0.0.1` | Tests the local TCP/IP stack using the loopback address. |
| `ping 192.168.1.1` | Tests connectivity to a gateway address. |
| `ping 8.8.8.8` | Tests reachability to an external public IP address. |
| `hostname` | Displays the computer name. |
| `getmac` | Displays the MAC address of network interfaces. |
| `tracert` | Displays traceroute syntax and options. |
| `nslookup` | Displays the default DNS server and opens an interactive prompt. |
| `nslookup google.com` | Resolves a domain name into IP addresses. |
| `tracert google.com` | Lists router hops toward a destination. |

> `ipconfig /release` and `ipconfig /renew` are included in the presentation's command reference table. No output for these two commands was captured, so none was invented.

## Observed Results

| Item | Value from This System |
|---|---|
| Windows version | `10.0.26300.10075` |
| Hostname | `umesh` |
| Active NIC | Realtek 8821CE Wireless LAN 802.11ac PCI-E NIC |
| MAC address | `38-D5-7A-32-5A-61` |
| IPv4 address | `192.168.0.117` |
| Subnet mask | `255.255.255.0` |
| Default gateway (active) | `192.168.0.1` |
| DNS servers | `192.168.0.1`, `0.0.0.0` |
| Loopback test | 4 replies, 0% loss, <1 ms |
| Gateway test | 4 replies, 0% loss, 9 ms average |
| External IP test | 4 replies, 0% loss, 26 ms average |
| Default DNS server shown | `UnKnown` at `fec0:0:0:ffff::1` |
| tracert google.com | Completed in 9 hops; hops 6 and 7 timed out, later hops replied |

> The results represent observations from the author's system during the experiment. They may differ on other computers or networks.

## Presentation Structure

| Slides | Section |
|---|---|
| 1 | Cover with student details |
| 2–3 | Aim, objectives, hardware and software requirements |
| 4–8 | Hardware identification, definitions, uses and comparison table |
| 9 | All-commands reference table |
| 10–23 | Verbatim Command Prompt output with explanations |
| 24 | Four-step ping troubleshooting ladder |
| 25–26 | Troubleshooting matrix and key terms |
| 27 | Closing slide |

## Repository Contents

| File | Description |
|---|---|
| `Computer Network Lab-1.pptx` | Final 27-slide presentation |
| `README.md` | Project documentation |

## Design and Typography

- Slide format: 16:9 widescreen.
- Theme: White corporate/academic design.
- Accent colors: Navy blue and cyan/light blue.
- Typography: Bookman Old Style used for every character on every slide.
- Hardware visuals: Real product photography sourced from Wikimedia Commons.
- Image credits: Provided on each slide.
- Command outputs: Reproduced exactly as captured.
- Output integrity: No invented, shortened, corrected, or omitted command outputs.
- PowerPoint structure: Editable shapes, tables, and text boxes.

## Author

**vanga umesh chandra — Roll No. 25MVCSER0264**

Department of Computer Science & Engineering

## Image Credits

Hardware photographs are sourced from Wikimedia Commons under their respective free licences. Product names and brand marks appearing in the photographs belong to their respective owners and are used here solely for educational identification.
