# TryHackMe : Networking

**Series:** TryHackMe Room Walkthroughs · Room 09
**Platform:** [TryHackMe](https://tryhackme.com/)
**Module:** Networking
**Focus:** Understanding network types, identifying devices via IP and MAC addresses, and using the Ping utility.
**Companion article:** [Hashnode, add link after publishing](https://darajat.hashnode.dev/networking-how-the-internet-actually-finds-you)

> **Series note:** This is Room 09 of an ongoing TryHackMe Room Walkthroughs series. Each entry documents method and understanding, not flags or quiz answers, so the rooms keep their learning value for other beginners.

---

## Objective

Get hands-on with the foundational concepts of computer networking. Learn how devices are identified on a network, the difference between public and private IP addresses, and how to test connectivity using the Ping command.

---

## Scope & Ethics

This report documents method and understanding, not the room's flags or quiz answers. Answers are intentionally omitted so the room retains its learning value for others. This is a study artifact, not a solution key.

---

## Environment

- Platform: TryHackMe, web-based interactive labs
- Room type: Foundational networking theory with interactive simulations
- Prerequisite knowledge assumed: None, beginner-friendly

---

## Lesson 1 : What is Networking?

**Core Idea:** A network is simply two or more devices connected together to share data.

Just like a friendship circle connects people with shared interests, a computer network connects devices (laptops, phones, servers, smart devices) so they can communicate. 

When we talk about the Internet, we are talking about a massive network of networks. It is divided into two main types:
- **Private Networks:** Small, local networks (like your home Wi-Fi).
- **Public Networks:** The Internet, which connects all these smaller private networks together.

---

## Lesson 2 : Identifying Devices (IP and MAC)

**Core Idea:** Devices need two forms of identification to communicate.

To send data to the right place, devices need an address. Think of it like a human having a name (which can change) and a fingerprint (which never changes). 

**1. IP Address (The Name)**
An IP (Internet Protocol) address is a logical address that can change based on where you connect. 
- **Private IP:** Used to identify devices *within* a local network (e.g., 192.168.1.77).
- **Public IP:** Used to identify the entire network on the Internet (provided by your ISP).
- **IPv4 vs. IPv6:** We ran out of IPv4 addresses (4.29 billion), so IPv6 was created to provide trillions more.

**2. MAC Address (The Fingerprint)**
A MAC (Media Access Control) address is a physical, unique hexadecimal address burned into the network interface card at the factory (e.g., a4:c3:f0:85:ac:2d). It cannot be changed natively.

**Defender's View (MAC Spoofing):**
Even though MAC addresses are physical, they can be faked in software, a process called **spoofing**. Attackers do this to bypass security filters. For example, if a hotel Wi-Fi blocks devices that haven't paid, an attacker can spoof the MAC address of a paid device to get free internet. 

---

## Lesson 3 : Pinging (ICMP)

**Core Idea:** Testing the connection.

Ping is a fundamental networking tool that uses ICMP (Internet Control Message Protocol) to test if a device is reachable and how long it takes for data to travel there and back.

**How it works:**
It sends an "echo request" and waits for an "echo reply". We ran pings against local addresses and public addresses (like 8.8.8.8) to observe the response time (measured in milliseconds).

---

## Key Takeaways

| Concept | Meaning |
| --- | --- |
| Network | Two or more connected devices. |
| Private IP | Identifies a device on a local network. |
| Public IP | Identifies a network on the internet. |
| MAC Address | A unique physical hardware address. |
| MAC Spoofing | Faking a MAC address to bypass network rules. |
| ICMP / Ping | A tool to test if a host is reachable. |

---

## Lessons Learned

- The Internet is just a massive collection of interconnected private networks.
- IP addresses are logical (can change) and MAC addresses are physical (burned into hardware).
- Security designs that rely solely on MAC addresses are vulnerable to spoofing.
- Ping is a quick way to verify network connectivity and latency.

---

## Next Steps

- Continue the TryHackMe Room Walkthroughs series. Next room to be confirmed.
- Practice identifying IP and MAC addresses using `ipconfig` or `ifconfig` on your own machine.
- Explore how attackers use ARP spoofing alongside MAC spoofing.

---

*Part of the TryHackMe Room Walkthroughs series. Companion article on Hashnode,[link](https://darajat.hashnode.dev/networking-how-the-internet-actually-finds-you)*

*Until then, keep exploring, keep experimenting, and keep learning.*
