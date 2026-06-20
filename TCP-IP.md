# The TCP/IP model: a complete reference

## 1. OSI vs TCP/IP — two ways of slicing the same stack

You'll see networking explained with two different layer models. They describe the same reality, just sliced differently.

| OSI (7 layers) | TCP/IP (4 layers) | What lives here |
|---|---|---|
| 7. Application | Application | HTTP, DNS, SMTP, SSH, etc. |
| 6. Presentation | Application | Encoding, encryption (TLS often mapped here) |
| 5. Session | Application | Session management |
| 4. Transport | Transport | TCP, UDP |
| 3. Network | Internet | IP, ICMP, ARP, IGMP |
| 2. Data Link | Link | Ethernet, Wi-Fi frames, MAC addresses |
| 1. Physical | Link | Cables, radio signals, voltages |

TCP/IP is the model the real internet actually runs on. OSI is mostly a teaching/reference framework. This document uses the 4-layer TCP/IP model, bottom to top: **Link → Internet → Transport → Application**.

**Each layer's unit of data has its own name:**

| Layer | Unit of data |
|---|---|
| Application | Message / Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet | Packet |
| Link | Frame |

Data moving down the stack is **encapsulation** — each layer wraps the layer above's data in its own header (and sometimes footer). Moving up the stack on the receiving end is **decapsulation** — each layer strips its header and hands the rest upward.

---

## 2. Link layer — getting bits onto the wire

**Job:** move frames between devices on the *same* physical network segment. No concept of the wider internet here — just "get this frame to the device next to me."

**Addressing:** MAC addresses (48-bit, burned into network hardware, e.g. `3C:5A:B4:1E:9F:02`). Unlike IP addresses, MAC addresses don't change when you move networks — they identify the physical interface.

### Protocols and standards

- **Ethernet (IEEE 802.3)** — the dominant wired LAN standard. Defines frame format, how devices share a cable or switch port, and how collisions are handled (largely irrelevant now that switches give each device its own dedicated link).
- **Wi-Fi (IEEE 802.11)** — wireless equivalent of Ethernet. Adds problems Ethernet doesn't have: signal interference, hidden nodes, and the need for encryption (WPA2/WPA3) since anyone in range can listen.
- **PPP (Point-to-Point Protocol)** — used for direct one-to-one links, historically dial-up and DSL, still used in some VPN tunnels.
- **ARP (Address Resolution Protocol)** — technically the bridge between this layer and the Internet layer. Resolves "I know this device's IP address, what's its MAC address?" by broadcasting a request on the local network. Without ARP, IP packets have nowhere to go once they reach the local segment.
- **VLAN tagging (802.1Q)** — lets one physical switch behave like several isolated logical networks.

**Key device:** the switch, which reads MAC addresses and forwards frames only to the correct port (instead of broadcasting to everyone).

---

## 3. Internet layer — addressing and routing across networks

**Job:** get a packet from any device, anywhere, to any other device, anywhere — possibly through dozens of intermediate routers. This is the layer that makes "the internet" actually inter-*net*-worked.

**Addressing:** IP addresses.
- **IPv4**: 32-bit, written as four octets (`192.168.1.1`). Only ~4.3 billion possible addresses — long exhausted for public use, which is why NAT (below) became essential.
- **IPv6**: 128-bit, written as eight hex groups (`2001:0db8:85a3:0000:0000:8a2e:0370:7334`). Designed to never run out; also simplifies routing and removes the need for NAT in principle.

### Protocols

- **IP (Internet Protocol)** — the core addressing and routing protocol. It's a "best-effort" service: IP itself makes no promise that a packet arrives, arrives once, or arrives in order. That reliability is TCP's job, one layer up. Each IP packet header includes source/destination address, a Time-To-Live (TTL) field that prevents packets looping forever, and fragmentation info if the packet is too big for a link.
- **ICMP (Internet Control Message Protocol)** — the internet's diagnostic and error-reporting protocol. It doesn't carry user data; it carries *messages about* the network. `ping` works by sending an ICMP Echo Request and waiting for an Echo Reply. `traceroute` works by sending packets with increasing TTL and reading the "TTL expired" ICMP errors that come back from each router along the path.
- **ARP** — see above; sits right at the Internet/Link boundary.
- **IGMP (Internet Group Management Protocol)** — manages multicast group membership, letting routers know which hosts want to receive a particular multicast stream (used in some video/conferencing and routing-protocol contexts).
- **IPsec** — a suite that adds authentication and encryption at this layer, used heavily in VPNs. It secures IP traffic itself, rather than relying on the application to add its own encryption.

### Concepts that live here

- **Subnetting / CIDR** — splitting an IP address range into smaller networks, written as `192.168.1.0/24` (the `/24` means the first 24 bits are the network portion).
- **NAT (Network Address Translation)** — lets many devices on a private network (`192.168.x.x`, `10.x.x.x`) share a single public IP address. Your router rewrites the source address of outgoing packets and tracks which internal device each response belongs to.
- **Fragmentation** — if a packet is bigger than a link's MTU (Maximum Transmission Unit, often 1500 bytes on Ethernet), IP splits it into fragments that get reassembled at the destination.

---

## 4. Transport layer — process-to-process delivery

**Job:** get data from a specific *program* on one machine to a specific *program* on another, and decide how carefully to do it.

**Addressing:** port numbers (0–65535). An IP address gets you to the right computer; a port gets you to the right application on it. The combination of IP address + port is called a **socket**.

### TCP (Transmission Control Protocol)

Connection-oriented, reliable, ordered. Used for anything where correctness matters more than speed: web pages, email, file transfers, most APIs.

- **Three-way handshake** opens a connection: `SYN → SYN-ACK → ACK` (covered in detail earlier in this conversation).
- **Four-way teardown** closes one: each side sends `FIN`, the other replies `ACK`, and this happens in both directions since TCP connections are full-duplex.
- **Sequence numbers and acknowledgments** track exactly which bytes have been sent and received, so missing data can be detected and resent.
- **Sliding window / flow control** lets the receiver tell the sender how much data it can handle before needing an ACK, preventing the receiver from being overwhelmed.
- **Congestion control** (slow start, congestion avoidance) makes TCP cautious about *how fast* to send, ramping up gradually and backing off sharply when packet loss suggests the network is congested.
- TCP header fields include: source port, destination port, sequence number, acknowledgment number, flags (SYN/ACK/FIN/RST/PSH), window size, checksum.

### UDP (User Datagram Protocol)

Connectionless, no handshake, no guaranteed delivery, no ordering guarantee. Much lighter header (just source port, destination port, length, checksum). Used where speed matters more than perfection, or where the application handles reliability itself: DNS queries, DHCP, video calls, online gaming, live streaming. A dropped UDP packet in a video call just causes a brief glitch — re-requesting it would arrive too late to matter anyway.

### QUIC

A newer transport protocol built on top of UDP, designed by Google and now standardized, that powers HTTP/3. It combines TCP-like reliability and ordering with TLS-level encryption built in from the start, and solves a problem TCP has — "head-of-line blocking," where one lost packet stalls everything behind it — by multiplexing independent streams that don't block each other.

### SCTP (Stream Control Transmission Protocol)

Less commonly seen by end users, but used in telecom signaling (and some WebRTC data channels). Supports multiple independent streams within one connection and can handle some packet loss more gracefully than TCP for certain use cases.

---

## 5. Application layer — what your programs actually say

This is where every protocol you interact with directly lives. Below is a near-complete rundown.

| Protocol | Default port(s) | Transport | Purpose |
|---|---|---|---|
| HTTP | 80 | TCP | Fetching and serving web pages |
| HTTPS | 443 | TCP (TLS-wrapped) | HTTP secured with encryption |
| HTTP/3 | 443 | QUIC (UDP) | Modern HTTP over QUIC |
| FTP | 20 (data), 21 (control) | TCP | File transfer, largely unencrypted/legacy |
| SFTP | 22 | TCP (via SSH) | Secure file transfer over SSH |
| SMTP | 25, 587 (submission) | TCP | Sending email between/to mail servers |
| POP3 | 110, 995 (TLS) | TCP | Downloading email, typically removing it from the server |
| IMAP | 143, 993 (TLS) | TCP | Reading email while keeping it synced on the server |
| DNS | 53 | UDP (queries), TCP (large/zone transfers) | Translating domain names to IP addresses |
| DHCP | 67 (server), 68 (client) | UDP | Automatically assigning IP addresses to devices joining a network |
| SSH | 22 | TCP | Encrypted remote login and command execution |
| Telnet | 23 | TCP | Unencrypted remote login — legacy, avoid in production |
| SNMP | 161, 162 (traps) | UDP | Monitoring and managing network devices |
| NTP | 123 | UDP | Synchronizing clocks across devices |
| TFTP | 69 | UDP | Minimal file transfer, often used to boot network devices |
| LDAP | 389, 636 (TLS) | TCP | Looking up directory information (users, organizations) |
| RTP / RTSP | varies | UDP (RTP), TCP (RTSP control) | Streaming audio/video media |
| WebSocket | 80, 443 | TCP | Persistent, full-duplex connection for real-time web apps |
| MQTT | 1883, 8883 (TLS) | TCP | Lightweight publish/subscribe messaging, common in IoT |

A quick note on **TLS/SSL**: it isn't tied to one layer cleanly — it wraps around the data just above the transport layer, encrypting whatever application protocol rides on top of it. That's literally the difference between HTTP and HTTPS: same protocol, with TLS wrapped around it.

---

## 6. Putting it all together — tracing a single web request

1. You type `example.com` into a browser.
2. **DNS** resolves the domain to an IP address (your device may check a local cache first, then ask a resolver, which may walk through root → TLD → authoritative servers if needed).
3. **TCP** performs the three-way handshake with the server's IP on port 443.
4. **TLS** performs its own handshake on top of that TCP connection, agreeing on encryption keys.
5. Your browser sends an **HTTPS** request (an HTTP request, encrypted by TLS).
6. That request is broken into **TCP segments**, each wrapped in an **IP packet** with source/destination addresses, each wrapped in an **Ethernet/Wi-Fi frame** with source/destination MAC addresses for the first hop.
7. **ARP** (if needed) resolves the MAC address of your local router so the frame knows where to go on the local network.
8. The packet hops across the internet through multiple routers, each one reading the IP header, decrementing TTL, and forwarding it toward the destination — using fresh Link-layer frames for each hop along the way.
9. The server receives the frames, strips each header going up the stack (decapsulation), TLS decrypts the payload, and the web application processes the HTTP request.
10. The response makes the same trip in reverse.
11. When you're done, TCP performs the four-way teardown to close the connection cleanly.

---

## 7. Quick glossary

- **Socket** — an IP address + port combination identifying one endpoint of a connection.
- **MTU** — the largest frame size a link can carry without fragmenting.
- **NAT** — translating private IP addresses to a shared public one.
- **CIDR** — the `/24`-style notation describing how many bits of an IP address are the network portion.
- **Encapsulation/decapsulation** — wrapping/unwrapping data in headers as it moves down/up the stack.
- **MAC address** — hardware address identifying a device on its local network segment.
- **TTL** — a counter in the IP header that prevents packets from looping forever.
