# NetPractice

*42 Lausanne project: ten broken networks to repair. These are the notes I wrote while solving them.*

![Laptops, a switch, a router and the Internet](docs/hero.jpg)

## In short

**The project.** Each level shows a network diagram where some hosts can't talk to each other. You fix IP addresses, subnet masks and routes until every goal is reached.

**What I did.** I solved the ten levels. My exported configurations are in `level1.json` to `level10.json`.

**What I learned.**

| Topic | The key point |
|---|---|
| IP address and mask | the mask decides which part names the network and which part names the host |
| Same network | two directly linked interfaces need the same network part and different addresses |
| Switch or router | a switch connects devices inside one network, a router connects networks |
| Subnetting | ranges on different links of a router must not overlap |
| Routes | the packet needs a way there, and the answer needs a way back |

---

## How I solve a level

1. **Start from what is fixed.** The values you can't edit decide all the others.
2. **Look at one link at a time.** Both ends use the same mask and fall in the same range.
3. **Compute the range**: network address, first host, last host, broadcast. Never give the first or the last one to a host.
4. **Check for overlaps** between the different links of each router.
5. **Add the routes.** A host's default gateway is the router's address *on the same link*.
6. **Check the way back** from the destination to the source.

![A packet crossing two routers, and the routes it needs](docs/routing.svg)

---

## Table of Contents

1. [Network Basics](#network-basics)
2. [Network Devices](#network-devices)
3. [IP Addressing](#ip-addressing)
4. [Subnet Masks](#subnet-masks)
5. [IP Address Assignment](#ip-address-assignment)
6. [Reserved IP Addresses](#reserved-ip-addresses)
7. [Subnetting](#subnetting)
8. [Default Routes](#default-routes)
9. [Packets](#packets)
10. [TCP Protocol](#tcp-protocol)
11. [TCP/IP Model](#tcpip-model)
12. [Wildcard Masks](#wildcard-masks)
13. [CIDR Notation](#cidr-notation)

---

## Network Basics

A **network** is an interconnection between multiple devices that can communicate and exchange data/resources with each other.

### Network Types

- **LAN (Local Area Network)**: Small local network covering a limited area like an office or home
- **WAN (Wide Area Network)**: Large network spanning multiple LANs across broader geographical areas

### Communication Requirements

Networks operate using:
- **Physical connections**: Cables, WiFi, Bluetooth, etc.
- **Addressing schemes**: IP addresses, MAC addresses, subnet masks
- **Protocols**: Rules governing data transfer and packet routing

---

## Network Devices

### MAC Address
A **MAC (Media Access Control) address** is a unique hardware identifier assigned to each network interface by its manufacturer. It identifies the interface at the data link layer. Software can override it.

### IP Address
An **IP address** is a logical address assigned to a device to identify it on a network and to route packets to it. IP addresses can be assigned:
- **Dynamically**: via DHCP (Dynamic Host Configuration Protocol)
- **Statically**: manually configured

### Switch
A **switch** connects multiple devices within a single local network (LAN).

**Key characteristics:**
- Creates a LAN by connecting devices together
- Operates at Layer 2 (Data Link layer)
- **Limitation**: Only provides local connectivity—no access to other networks or the Internet

### Router
A **router** interconnects two or more networks (LANs) and routes traffic between them.

**Key characteristics:**
- Connects multiple LANs or a LAN to the Internet
- Operates at Layer 3 (Network layer)
- Routes packets based on IP addresses
- Number of connections depends on available ports

**Example configuration:**
- **Port 1 (WAN)**: Connection to Internet/ISP
- **Ports 2-4 (LAN)**: Wired connections to local devices
- **WiFi interface**: Wireless connections

---

## IP Addressing

An **IP address** uniquely identifies a device on a network, enabling communication and data exchange. While unique at any given moment, IP addresses can change if:
- Dynamically assigned (DHCP)
- Manually reconfigured (static)

### IPv4 Structure

**IPv4** consists of **32 bits** divided into two parts:
- **Network portion**: Identifies the network
- **Host portion**: Identifies the specific device within that network

**Example**: `192.168.1.25/24`
- First 24 bits → Network identifier
- Last 8 bits → Host identifier

The division between network and host portions is determined by the **subnet mask**.

### IPv6 Structure

**IPv6** consists of **128 bits** with the same concept:
- **Network portion**: Identifies the network
- **Interface ID**: Identifies the host (equivalent to IPv4's host portion)

---

## Subnet Masks

A **subnet mask** defines the boundary between the network portion and host portion of an IP address.

### How It Works

An IPv4 address contains **32 bits** divided into four octets (8 bits each), separated by dots.

**Example**: `192.168.1.1` with subnet mask `/26` (or `255.255.255.192`)

```
192      .168      .1        .1
11000000.10101000.00000001.00000001  (IP address in binary)

255      .255      .255      .192
11111111.11111111.11111111.11000000  (Subnet mask in binary)
         ↑                      ↑
    Network portion (26 bits)   Host portion (6 bits)
```

### The quick method

The **block size** is `256 - last non-255 byte of the mask`. For `/26` (`.192`) it is 64, so the networks start at 0, 64, 128 and 192.

### Subnet Mask Reference Table

| CIDR | Total IPs | Usable Hosts | Subnet Mask (Decimal) | Network + Broadcast |
|------|-----------|--------------|----------------------|---------------------|
| /32  | 1         | 1            | 255.255.255.255      | Special case (host route) |
| /31  | 2         | 2*           | 255.255.255.254      | Point-to-point links only |
| /30  | 4         | 2            | 255.255.255.252      | 1 network + 2 usable + 1 broadcast |
| /29  | 8         | 6            | 255.255.255.248      | 1 network + 6 usable + 1 broadcast |
| /28  | 16        | 14           | 255.255.255.240      | 1 network + 14 usable + 1 broadcast |
| /27  | 32        | 30           | 255.255.255.224      | 1 network + 30 usable + 1 broadcast |
| /26  | 64        | 62           | 255.255.255.192      | 1 network + 62 usable + 1 broadcast |
| /25  | 128       | 126          | 255.255.255.128      | 1 network + 126 usable + 1 broadcast |
| /24  | 256       | 254          | 255.255.255.0        | 1 network + 254 usable + 1 broadcast |
| /23  | 512       | 510          | 255.255.254.0        | 1 network + 510 usable + 1 broadcast |
| /22  | 1,024     | 1,022        | 255.255.252.0        | 1 network + 1,022 usable + 1 broadcast |
| /21  | 2,048     | 2,046        | 255.255.248.0        | 1 network + 2,046 usable + 1 broadcast |
| /20  | 4,096     | 4,094        | 255.255.240.0        | 1 network + 4,094 usable + 1 broadcast |
| /16  | 65,536    | 65,534       | 255.255.0.0          | 1 network + 65,534 usable + 1 broadcast |
| /8   | 16,777,216| 16,777,214   | 255.0.0.0            | 1 network + 16,777,214 usable + 1 broadcast |

**Note**: For most subnet masks (/30 to /8), **2 addresses are reserved**:
- **Network address** (first IP): Identifies the network itself
- **Broadcast address** (last IP): Used to send messages to all hosts on the network

**/31 is a special case**: Used for point-to-point links where no broadcast is needed (RFC 3021)

---

## IP Address Assignment

### Example Network: `192.168.67.0/24`

Given one device has IP `192.168.67.221`, what IPs can the other 3 devices have?

**Reserved addresses:**
- `192.168.67.0` → Network address
- `192.168.67.255` → Broadcast address

**Valid range:** `192.168.67.1` to `192.168.67.254` (254 usable addresses)

**Assignment methods:**
- Sequential (192.168.67.1, 192.168.67.2, 192.168.67.3...)
- Random within valid range
- Both are valid as long as within the usable range

**Important**: The usable range is always limited by the subnet mask, not just the octet boundaries.

---

## Reserved IP Addresses

| IP Address Range | Purpose | Classification |
|------------------|---------|----------------|
| `10.0.0.0` - `10.255.255.255` | Private network (Class A) | RFC 1918 |
| `127.0.0.0` - `127.255.255.255` | Loopback and internal testing | Localhost |
| `172.16.0.0` - `172.31.255.255` | Private network (Class B) | RFC 1918 |
| `192.168.0.0` - `192.168.255.255` | Private network (Class C) | RFC 1918 |
| `169.254.0.0` - `169.254.255.255` | Link-local/APIPA auto-configuration | Automatic private IP |
| `224.0.0.0` - `239.255.255.255` | Multicast (Class D) | Group communication |
| `240.0.0.0` - `255.255.255.255` | Experimental (Class E) | Research/reserved |
| `0.0.0.0/0` | Default route (a routing notation, not an address range) | All networks |
| `255.255.255.255` | Limited broadcast address | Local network broadcast |

---

## Subnetting

**Subnetting** is the practice of dividing a larger network into smaller sub-networks for better organization, security, and troubleshooting.

### Example: Dividing `192.168.1.0/24` into Four /26 Subnets

![One /24 network cut into four /26 subnets](docs/subnetting.svg)

```
Original network: 192.168.1.0/24 (256 addresses)

Subnet A: 192.168.1.0/26
  - Network:     192.168.1.0
  - Usable IPs:  192.168.1.1   to 192.168.1.62
  - Broadcast:   192.168.1.63

Subnet B: 192.168.1.64/26
  - Network:     192.168.1.64
  - Usable IPs:  192.168.1.65  to 192.168.1.126
  - Broadcast:   192.168.1.127

Subnet C: 192.168.1.128/26
  - Network:     192.168.1.128
  - Usable IPs:  192.168.1.129 to 192.168.1.190
  - Broadcast:   192.168.1.191

Subnet D: 192.168.1.192/26
  - Network:     192.168.1.192
  - Usable IPs:  192.168.1.193 to 192.168.1.254
  - Broadcast:   192.168.1.255
```

**Benefits:**
- Improved security through isolation
- Better network performance (reduced broadcast domains)
- Easier troubleshooting and management
- Logical organization of network segments

---

## Default Routes

A **default route** (also called a gateway of last resort) is the path a packet takes when no specific route exists in the routing table.

**Notation:** `0.0.0.0/0` (matches all possible destinations)

### How It Works

1. Device attempts to reach a destination IP
2. Routing table is checked for matching routes
3. If no specific match is found → packet is sent to the default gateway
4. Gateway forwards packet toward the destination

When several routes match, the **most specific** one (the longest prefix) wins. That is why the default route is only used as a last resort.

### Example

**Local network:** `192.168.1.0/24`  
**Gateway:** `192.168.1.1`  
**Target:** `8.8.8.8` (Google DNS)

**Process:**
```
Computer (192.168.1.10) wants to reach 8.8.8.8
   ↓
Checks routing table: No route for 8.8.8.8
   ↓
Uses default route (0.0.0.0/0) → sends to gateway 192.168.1.1
   ↓
Gateway forwards packet to Internet
   ↓
Packet reaches 8.8.8.8
```

---

## Packets

A **packet** is a formatted unit of data that travels across a network.

### Packet Structure

An IP packet travels inside a frame of the local link (Ethernet for example):

```
┌─────────────── Ethernet frame ───────────────────────┐
│ Frame header: source and destination MAC addresses   │
│  ┌──────────── IP packet ─────────────────────────┐  │
│  │ HEADER: source IP, destination IP,             │  │
│  │         protocol (TCP/UDP/ICMP), TTL, checksum │  │
│  │ PAYLOAD: the data being transmitted            │  │
│  └────────────────────────────────────────────────┘  │
│ Trailer: error check (FCS)                           │
└──────────────────────────────────────────────────────┘
```

At each router, the frame is replaced for the next link, while the IP addresses stay the same (without NAT).

### Typical Journey

```
Computer A (192.168.1.10)
   ↓ Creates packet with source/destination
Switch
   ↓ Forwards to correct port
Router (if needed)
   ↓ Routes based on IP
Computer B (192.168.1.20)
   ↓ Receives and processes packet
```

---

## TCP Protocol

**TCP (Transmission Control Protocol)** is a connection-oriented transport protocol that ensures reliable, ordered delivery of data.

### Key Features

1. **Connection Establishment**: Three-way handshake
   ```
   Client → Server: SYN (Synchronize)
   Server → Client: SYN-ACK (Synchronize-Acknowledge)
   Client → Server: ACK (Acknowledge)
   Connection established ✓
   ```

2. **Reliable Transmission**:
   - Acknowledgment of received packets
   - Automatic retransmission of lost packets
   - Error detection (damaged segments are sent again)

3. **Ordered Delivery**:
   - Sequence numbers ensure data arrives in order
   - Out-of-order packets are reordered at destination

4. **Flow Control**:
   - Adapts transmission rate to receiver's capacity
   - Prevents overwhelming the receiving device

### Common Applications

- **Web browsing** (HTTP/HTTPS)
- **Email** (SMTP, IMAP, POP3)
- **File transfers** (FTP, SFTP)
- **Remote access** (SSH)

Use TCP when data integrity and order are critical.

---

## TCP/IP Model

The **TCP/IP model** is a four-layer framework defining how data is transmitted across networks.

### Layer Structure

```
┌─────────────────────────────────────────────┐
│  Layer 4: APPLICATION                       │
│  - User-facing protocols                    │
│  - HTTP, FTP, SMTP, DNS, SSH                │
├─────────────────────────────────────────────┤
│  Layer 3: TRANSPORT                         │
│  - End-to-end connections                   │
│  - TCP (reliable), UDP (fast)               │
├─────────────────────────────────────────────┤
│  Layer 2: INTERNET                          │
│  - Packet routing                           │
│  - IP, ICMP, ARP                            │
├─────────────────────────────────────────────┤
│  Layer 1: NETWORK ACCESS                    │
│  - Physical transmission                    │
│  - Ethernet, WiFi, PPP                      │
└─────────────────────────────────────────────┘
```

### Data Flow

```
Application generates data
   ↓
Transport layer segments data, adds port numbers
   ↓
Internet layer adds IP addresses, routes packets
   ↓
Network Access layer transmits bits physically
   ↓
Destination reverses the process
```

---

## Wildcard Masks

A **wildcard mask** is the inverse of a subnet mask, specifying which bits of an IP address can vary when matching.

### Calculation

```
Wildcard Mask = 255.255.255.255 - Subnet Mask
```

### Examples

| Subnet Mask | CIDR | Wildcard Mask | Interpretation |
|-------------|------|---------------|----------------|
| 255.255.255.0 | /24 | 0.0.0.255 | Last octet can vary (256 addresses) |
| 255.255.255.252 | /30 | 0.0.0.3 | Last 2 bits can vary (4 addresses) |
| 255.255.0.0 | /16 | 0.0.255.255 | Last 2 octets can vary (65,536 addresses) |

### Primary Use: Access Control Lists (ACLs)

**Example ACL rule on a router:**
```
permit 192.168.1.0 0.0.0.255
```
This matches all IPs from `192.168.1.0` to `192.168.1.255`.

**Binary explanation:**
```
IP:       192.168.1.0   = 11000000.10101000.00000001.00000000
Wildcard: 0.0.0.255     = 00000000.00000000.00000000.11111111
                          \_____fixed_____/ \_variable_/
```

---

## CIDR Notation

**CIDR (Classless Inter-Domain Routing)** replaced the rigid Class A/B/C system with flexible subnet notation.

### Before CIDR (Classful Addressing)

| Class | Range | Default Mask | Networks | Hosts per Network |
|-------|-------|--------------|----------|-------------------|
| A | 1.0.0.0 - 126.255.255.255 | /8 | 126 | 16,777,214 |
| B | 128.0.0.0 - 191.255.255.255 | /16 | 16,384 | 65,534 |
| C | 192.0.0.0 - 223.255.255.255 | /24 | 2,097,152 | 254 |

**Problem**: Wasteful—you got a full /8, /16, or /24 even if you needed fewer addresses.

### With CIDR (Flexible Subnetting)

**Notation**: `IP_address/prefix_length`

**Example**: `192.168.0.0/22`

This represents:
- **Network prefix**: 22 bits
- **Host portion**: 32 - 22 = 10 bits
- **Total addresses**: 2^10 = 1,024 IPs

### Route Aggregation (Supernetting)

CIDR enables combining multiple networks into a single route:

```
Individual routes:
  192.168.0.0/24
  192.168.1.0/24
  192.168.2.0/24
  192.168.3.0/24

Aggregated as:
  192.168.0.0/22  (covers all four /24 networks)
```

### Benefits

- **Address conservation**: Allocate only what's needed
- **Routing efficiency**: Smaller routing tables through aggregation
- **Flexibility**: Create networks of any size
- **Scalability**: Better Internet routing table management

---

## Additional Resources

- [RFC 791 - Internet Protocol](https://tools.ietf.org/html/rfc791)
- [RFC 793 - Transmission Control Protocol](https://tools.ietf.org/html/rfc793)
- [RFC 1918 - Private Address Space](https://tools.ietf.org/html/rfc1918)
- [RFC 4632 - CIDR](https://tools.ietf.org/html/rfc4632)
- [Subnet Calculator](https://www.subnet-calculator.com/)

---

*My other 42 projects: [Minishell](https://github.com/sedto/Minishell) · [Philosophers](https://github.com/sedto/Philo) · [Push Swap](https://github.com/sedto/PushSwap) · [So Long](https://github.com/sedto/So_Long) · [C++98 modules](https://github.com/sedto/CPP-98)*
