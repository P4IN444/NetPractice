*This project has been created as part of the 42 curriculum by aamajjou.*

# NetPractice

## Description

**NetPractice** is a 42 project that introduces the basics of **computer networking** through a set of simulated networks.

The goal is to fix 10 broken network diagrams (levels) by editing the configurable fields (IP addresses, subnet masks, routing tables, default gateways) until every objective of the level is reached. Each level shows:

- a network diagram (hosts, routers, switches, internet, subnets),
- one or more **goals** (e.g. "host A must be able to reach host B"),
- a **log panel** that traces every packet hop by hop and explains where and why it fails.

Everything runs locally in the browser. The networks are fictitious and are **not** connected to any real network.

What this project teaches:

- how to read and write **IPv4 addresses** and **subnet masks** (including CIDR notation),
- how to split a network into **subnets** and compute network / broadcast / usable host addresses,
- how **routers**, **switches** and **default gateways** work together,
- how to read a **routing table** and debug a packet path from the logs.

---

## Instructions

### 1. Run the training interface

1. Download and extract the archive attached to the project page.
2. In the extracted folder, run:

   ```bash
   ./run.sh
   ```

   This starts a local web server and opens the interface in your browser.

3. If `run.sh` does not work, start the server manually (the port can be changed):

   ```bash
   python3 -m http.server 49242
   ```

   Then open `http://localhost:49242` in your browser.

### 2. Use the interface

- **Training tab**: enter your intranet login (`aamajjou`) to get your personal configuration. This is very important: the login is used to generate and identify your configs.
- **Evaluation tab**: generates a random configuration, useful to practice for the defense.
- **[Check again]**: verifies whether the current configuration reaches the goals.
- **[Get my config]**: downloads the configuration of the current level as a file.
- **[Next level]**: appears once the level is solved.
- Only the **unshaded** fields can be modified.
- Read the logs at the bottom of the page: they tell you exactly where a packet is dropped (invalid IP, wrong mask, missing route, missing gateway, ...).

### 3. Export the configurations

Before moving to the next level, click **[Get my config]** and keep the downloaded file. Do this for each of the 10 levels.

### 4. Submission requirements

- **10 exported configuration files (one per level) must be placed at the root of the repository**, together with this `README.md`.
- Double-check the file names before pushing.
- Only the content of the Git repository is evaluated.
- During the defense, **3 random levels** must be solved in a **limited amount of time**.
- No external tools are allowed during the evaluation. A simple calculator such as `bc` is tolerated, but it is the limit.

---

## Resources

### Networking concepts studied

#### TCP/IP addressing

Every device on an IP network needs an **IP address** to be identified, and a **subnet mask** to know which part of that address identifies the network and which part identifies the host.

#### IPv4

- 32 bits, written as 4 decimal octets: `192.168.1.10`.
- About 4.3 billion addresses in total.
- Special ranges worth knowing:

| Range | Purpose |
|---|---|
| `10.0.0.0/8` | Private (RFC 1918) |
| `172.16.0.0/12` | Private (RFC 1918) |
| `192.168.0.0/16` | Private (RFC 1918) |
| `127.0.0.0/8` | Loopback (`127.0.0.1` = localhost) |
| `169.254.0.0/16` | Link-local (APIPA) |
| `0.0.0.0/0` | "Any address" = default route |

- Historical classes (A: `/8`, B: `/16`, C: `/24`) are replaced today by **CIDR** (classless addressing), where the prefix length can be any value from `/0` to `/32`.

#### IPv6

- 128 bits, written as 8 groups of 4 hexadecimal digits: `2001:0db8:0000:0000:0000:0000:0000:0001`.
- Can be shortened: leading zeros are dropped and one run of zero groups becomes `::` → `2001:db8::1`.
- A typical subnet is a `/64` (64 bits network, 64 bits host).
- Special addresses: `::1` (loopback), `fe80::/10` (link-local), `fc00::/7` (unique local, the IPv6 "private"), `2000::/3` (global unicast).
- There is **no broadcast** in IPv6 (multicast is used instead) and the address space is large enough to avoid the need for NAT.
- The NetPractice levels use IPv4 only; IPv6 was studied for general understanding.

#### Subnet mask and CIDR notation

The mask separates the **network bits** (1s) from the **host bits** (0s).

| CIDR | Mask | Addresses per subnet | Usable hosts |
|---|---|---|---|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |
| `/31` | `255.255.255.254` | 2 | point-to-point link (RFC 3021) |

Useful formulas:

- Addresses in a subnet = `2^(32 - prefix)`
- Usable hosts = `2^(32 - prefix) - 2` (minus the network and broadcast addresses)
- Network address = `IP AND mask`
- Broadcast address = network address with all host bits set to 1
- Usable range = network address + 1 → broadcast address - 1

#### Subnetting

Subnetting means cutting a bigger network into smaller ones by borrowing bits from the host part.

Worked example: `192.168.1.130/26`

- Mask: `255.255.255.192` (block size = 64)
- Network address: `192.168.1.128`
- Broadcast address: `192.168.1.191`
- Usable hosts: `192.168.1.129` → `192.168.1.190` (62 hosts)

#### Default gateway and routing

- A **default gateway** is the router interface a host sends packets to when the destination is **not** in its own subnet. It must be in the same subnet as the host.
- A **routing table** maps a destination network to a next hop (gateway). The route `0.0.0.0/0` is the **default route** (matches everything not matched by a more specific route).
- A router forwards a packet by choosing the **most specific** matching route (longest prefix match).
- Each router interface belongs to a different subnet.

#### Switches and routers

| | Switch | Router |
|---|---|---|
| OSI layer | 2 (Data link) | 3 (Network) |
| Uses | MAC addresses | IP addresses |
| Role | Connects devices **inside** the same network (same broadcast domain) | Connects **different** networks together and routes packets between them |
| Needs IP config? | No (for plain switching) | Yes, one IP per interface |

A **hub** repeats everything to all ports (layer 1); a switch learns MAC addresses and only forwards frames to the right port.

#### OSI layers

| # | Layer | Example / PDU |
|---|---|---|
| 7 | Application | HTTP, DNS, SSH |
| 6 | Presentation | TLS, encoding |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP (segments / datagrams) |
| 3 | Network | IP, ICMP (packets) |
| 2 | Data link | Ethernet, MAC, ARP (frames) |
| 1 | Physical | Cables, Wi-Fi, bits |

NetPractice mostly works on **layer 3** (IP addressing and routing), with layer 2 devices (switches) in the diagrams.

#### Rules of thumb used to solve the levels

- Both ends of a link must be in the **same subnet** (same network address, same mask).
- Two different links on the same router must be in **different** subnets.
- A host cannot use the **network address** or the **broadcast address** of its subnet.
- Two interfaces cannot share the same IP in the same network.
- The host's default gateway must be an IP of a router interface in the **host's own subnet**.
- A router needs a route (or a default route) towards every network it does not directly touch, and the return path must also exist.
- Keep the **mask** big enough for the number of hosts required in a subnet, but not so big that two links overlap in the same address range.

### References

- [RFC 791 – Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 8200 – Internet Protocol, Version 6 (IPv6)](https://datatracker.ietf.org/doc/html/rfc8200)
- [RFC 1918 – Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 – Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [RFC 826 – Address Resolution Protocol (ARP)](https://datatracker.ietf.org/doc/html/rfc826)
- [Cloudflare Learning Center – What is the OSI model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [Wikipedia – Subnet](https://en.wikipedia.org/wiki/Subnet)
- [Wikipedia – Classless Inter-Domain Routing](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)
- [Jeremy's IT Lab – Free CCNA 200-301 course (YouTube)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ)

### Use of AI

In line with the AI guidelines of the subject, AI was used in a limited and controlled way:

- **Task:** help writing and structuring **this `README.md` only**
- **Not used for:** solving the NetPractice levels. The levels were solved and their configurations exported by aamajjou from the training interface.
