
```

CHAPTER 2: APPLICATION LAYER

1. PRINCIPLES OF NETWORK APPLICATIONS
   │
   ├── 1.1 Network Application Architectures
   │   │
   │   ├── Client-Server Architecture
   │   │   ├── Dedicated Servers
   │   │   ├── Client-Server Communication
   │   │   └── Server Addressing
   │   │
   │   └── Peer-to-Peer (P2P) Architecture
   │       ├── Peer Communication
   │       ├── Decentralisation
   │       ├── Self-Scalability
   │       └── Challenges
   │
   ├── 1.2 Process Communication
   │   │
   │   ├── Processes
   │   ├── Communication Between Processes
   │   ├── Socket Interface
   │   │   ├── Application Programming Interface (API)
   │   │   └── Application-to-Transport Interface
   │   │
   │   └── Process Addressing
   │       ├── IP Address
   │       └── Port Number
   │
   ├── 1.3 Choosing a Transport-Layer Protocol
   │   │
   │   └── Application Requirements
   │       ├── Reliable Data Transfer
   │       ├── Throughput
   │       ├── Timing (Delay & Jitter)
   │       └── Security
   │
   ├── 1.4 Transport Services
   │   │
   │   ├── TCP vs. UDP
   │   │   ├── Connection-Oriented vs. Connectionless
   │   │   ├── Reliable vs. Best-Effort Delivery
   │   │   ├── Byte Stream vs. Datagrams
   │   │   └── Flow Control & Congestion Control
   │   │
   │   ├── Services Not Guaranteed by TCP / UDP
   │   │   ├── Throughput
   │   │   └── Timing
   │   │
   │   ├── Transport Layer Security (TLS)
   │   │   ├── Confidentiality
   │   │   ├── Data Integrity
   │   │   └── Endpoint Authentication
   │   │
   │   ├── Application Protocols & Transport Protocols
   │   │   ├── TCP-Based Applications
   │   │   ├── UDP-Based Applications
   │   │   └── Protocol Stacks (HTTP / HTTPS / HTTP/3)
   │   │
   │   └── QUIC
   │       ├── Reliable Data Transfer
   │       ├── Flow Control & Congestion Control
   │       ├── Independent Streams
   │       └── Integrated TLS 1.3
   │
   └── 1.5 Application-Layer Protocol
       ├── Message Types
       ├── Syntax
       ├── Semantics
       └── Rules

2. WEB AND HTTP
   │
   ├── 2.1 HTTP Fundamentals
   │   │
   │   ├── HTTP Architecture
   │   │   ├── Client-Server Model
   │   │   ├── HTTP Client
   │   │   └── HTTP Server
   │   │
   │   ├── Web Pages & Objects
   │   │   ├── Base HTML File
   │   │   ├── Embedded Objects
   │   │   └── Object URLs
   │   │
   │   ├── URL Structure
   │   │   ├── Scheme
   │   │   ├── Hostname
   │   │   └── Pathname
   │   │
   │   ├── HTTP Request-Response Workflow
   │   │   ├── Client Request
   │   │   ├── Server Response
   │   │   └── Object Retrieval
   │   │
   │   ├── HTTP Statelessness
   │   │   ├── Independent Requests
   │   │   └── Maintaining State Through Cookies & Sessions
   │   │
   │   └── Evolution of HTTP
   │       ├── HTTP/1.0
   │       ├── HTTP/1.1
   │       ├── HTTP/2
   │       └── HTTP/3
   │
   ├── 2.2 HTTP Connections
   │   │
   │   ├── Non-Persistent HTTP
   │   │   ├── TCP Connection per Object
   │   │   └── Connection Establishment & Closure
   │   │
   │   ├── Persistent HTTP
   │   │   ├── Connection Reuse
   │   │   └── Multiple Requests per Connection
   │   │
   │   └── Performance Comparison
   │       ├── Round-Trip Time (RTT)
   │       ├── TCP Connection Establishment
   │       └── Object Response Time
   │
   ├── 2.3 HTTP Message Format
   │   │
   │   ├── HTTP Request Message
   │   │   ├── Request Line (Method, URL, Version)
   │   │   ├── Header Fields
   │   │   ├── Blank Line
   │   │   └── Optional Message Body
   │   │
   │   ├── HTTP Response Message
   │   │   ├── Status Line
   │   │   ├── Header Fields
   │   │   ├── Blank Line
   │   │   └── Optional Message Body
   │   │
   │   ├── HTTP Methods
   │   │   ├── GET / HEAD
   │   │   ├── POST
   │   │   ├── PUT / PATCH
   │   │   └── DELETE
   │   │
   │   └── HTTP Status Codes
   │       ├── 1xx Informational
   │       ├── 2xx Success
   │       ├── 3xx Redirection
   │       ├── 4xx Client Error
   │       └── 5xx Server Error
   │
   ├── 2.4 Cookies & User-Server Interaction
   │   │
   │   ├── Cookie Fundamentals
   │   ├── Cookie Components
   │   │   ├── Set-Cookie Response Header
   │   │   ├── Cookie Request Header
   │   │   ├── Browser Storage
   │   │   └── Server-Side Database
   │   │
   │   ├── Cookie Workflow
   │   │   ├── Cookie Creation
   │   │   ├── Browser Storage
   │   │   └── Subsequent Request Identification
   │   │
   │   └── Applications of Cookies
   │       ├── Authentication
   │       ├── Shopping Carts
   │       ├── Personalisation
   │       └── Tracking
   │
   ├── 2.5 Browser Caching
   │   │
   │   ├── Caching Fundamentals
   │   │   ├── Local Object Storage
   │   │   ├── Cache Retrieval
   │   │   └── Performance Benefits
   │   │
   │   ├── Cache Freshness Problem
   │   │   └── Stale Content
   │   │
   │   └── HTTP Caching Mechanisms
   │       ├── Cache-Control
   │       │   ├── no-store
   │       │   ├── no-cache
   │       │   └── max-age
   │       │
   │       └── Conditional GET
   │           ├── If-Modified-Since
   │           ├── 304 Not Modified
   │           ├── 200 OK (Updated Object)
   │           └── Conditional GET Workflow
   │
   ├── 2.6 HTTP/2
   │   │
   │   ├── Motivation & Architecture
   │   │   ├── HTTP/1.1 Limitations
   │   │   ├── Head-of-Line (HOL) Blocking
   │   │   └── Single TCP Connection
   │   │
   │   ├── Multiplexing
   │   │   ├── Binary Framing
   │   │   ├── Frames & Streams
   │   │   └── Interleaving & Reassembly
   │   │
   │   ├── Request Prioritisation
   │   │   ├── Stream Weights
   │   │   └── Resource Scheduling
   │   │
   │   ├── Server Push
   │   │   └── Proactive Resource Delivery
   │   │
   │   ├── Header Compression
   │   │   └── HPACK
   │   │
   │   └── Limitations & Comparison
   │       ├── TCP-Level HOL Blocking
   │       └── HTTP/1.1 vs. HTTP/2
   │
   └── 2.7 HTTP/3 & QUIC
       │
       ├── QUIC Fundamentals
       │   ├── QUIC over UDP
       │   ├── Application-Layer Sublayer
       │   └── RFC 9000
       │
       ├── Connection Establishment
       │   ├── Integrated TLS 1.3 Handshake
       │   ├── 1-RTT Establishment
       │   └── 0-RTT Resumption
       │
       ├── Independent Streams
       │   ├── Stream-Level Reliability
       │   ├── Multiplexing
       │   └── Avoiding TCP-Level HOL Blocking
       │
       ├── QUIC Services
       │   ├── Reliable Data Transfer
       │   ├── Congestion Control
       │   ├── Flow Control
       │   ├── Integrated Encryption
       │   └── Connection Migration
       │
       ├── HTTP/3 Architecture
       │   ├── HTTP over QUIC
       │   └── QPACK Header Compression
       │
       └── HTTP Evolution Comparison
           ├── HTTP/1.1 vs. HTTP/2 vs. HTTP/3
           └── Key Takeaways

3. E-MAIL AND SMTP
   │
   ├── 3.1 E-mail Architecture
   │   │
   │   ├── User Agents
   │   ├── Mail Servers
   │   │   ├── User Mailboxes
   │   │   ├── Outgoing Message Queues
   │   │   ├── User Authentication
   │   │   └── Delivery Retry Mechanism
   │   │
   │   └── SMTP Components
   │       ├── SMTP Client
   │       └── SMTP Server
   │
   ├── 3.2 E-mail Delivery Workflow
   │   │
   │   ├── Submission
   │   │   ├── User Agent
   │   │   ├── SMTP / HTTP
   │   │   └── Outgoing Queue
   │   │
   │   ├── Transfer
   │   │   ├── SMTP Client
   │   │   ├── TCP Connection
   │   │   └── Recipient Mailbox
   │   │
   │   └── Retrieval
   │       ├── HTTP / IMAP
   │       └── Recipient User Agent
   │
   ├── 3.3 SMTP Message Transfer
   │   │
   │   ├── SMTP Characteristics
   │   │   ├── Application-Layer Protocol
   │   │   ├── TCP Port 25
   │   │   ├── Command-Response Protocol
   │   │   └── Persistent Connections
   │   │
   │   ├── Connection & Handshaking
   │   │   ├── TCP Connection
   │   │   ├── Client-Server Introduction
   │   │   ├── Sender & Recipient Identification
   │   │   └── Message Transfer & Termination
   │   │
   │   ├── SMTP Commands & Responses
   │   │   ├── HELO
   │   │   ├── MAIL FROM / RCPT TO
   │   │   ├── DATA / QUIT
   │   │   └── SMTP Response Codes
   │   │
   │   ├── Message Termination
   │   │   └── CRLF.CRLF
   │   │
   │   ├── Persistent Connections
   │   │   └── Multiple Messages per TCP Connection
   │   │
   │   └── Traditional SMTP Limitation
   │       ├── 7-bit ASCII Restriction
   │       └── Encoding Binary Attachments
   │
   ├── 3.4 E-mail Message Format
   │   │
   │   ├── Message Header
   │   │   ├── From
   │   │   ├── To
   │   │   └── Subject
   │   │
   │   ├── Message Body
   │   ├── Header-Body Separation
   │   └── SMTP Commands vs. Message Headers
   │       ├── RFC 5321
   │       └── RFC 5322
   │
   └── 3.5 Mail Access Protocols
       │
       ├── Why SMTP Cannot Retrieve E-mails
       │   ├── Push vs. Pull
       │   └── Delivery vs. Retrieval
       │
       ├── Always-On Shared Mail Servers
       │   ├── Centralised Mailbox Storage
       │   └── User Authentication
       │
       └── Retrieval Methods
           ├── HTTP (Webmail)
           └── IMAP (Mail Access & Management)

4. DOMAIN NAME SYSTEM (DNS)
   │
   ├── 4.1 DNS Fundamentals
   │   │
   │   ├── Hostname vs. IP Address
   │   ├── DNS as a Distributed Database
   │   └── DNS as an Application-Layer Protocol
   │       └── UDP Port 53
   │
   ├── 4.2 Services Provided by DNS
   │   │
   │   ├── Hostname-to-IP Translation
   │   ├── Host Aliasing
   │   │   ├── Canonical Hostname
   │   │   └── Alias Hostname
   │   │
   │   ├── Mail Server Aliasing
   │   │   └── MX Records
   │   │
   │   └── Load Distribution
   │       ├── Replicated Servers
   │       └── DNS Response Rotation
   │
   ├── 4.3 DNS Resolution & Architecture
   │   │
   │   ├── DNS Resolution Workflow
   │   │   ├── Hostname Extraction
   │   │   ├── DNS Client Query
   │   │   ├── DNS Server Resolution
   │   │   └── IP Address Returned to Application
   │   │
   │   ├── Why DNS Is Distributed
   │   │   ├── Single Point of Failure
   │   │   ├── High Traffic
   │   │   ├── High Delay
   │   │   └── Database Maintenance
   │   │
   │   ├── DNS Server Hierarchy
   │   │   ├── Root DNS Servers
   │   │   ├── TLD DNS Servers
   │   │   └── Authoritative DNS Servers
   │   │
   │   └── Local DNS Server
   │       ├── ISP / Institutional Resolver
   │       ├── DNS Proxy
   │       └── DHCP-Based Configuration
   │
   ├── 4.4 DNS Queries & Caching
   │   │
   │   ├── Recursive Queries
   │   ├── Iterative Queries
   │   ├── DNS Resolution Message Flow
   │   └── DNS Caching
   │       ├── Cached Resource Records
   │       ├── Time to Live (TTL)
   │       └── Reduced Lookup Delay & Traffic
   │
   ├── 4.5 DNS Resource Records
   │   │
   │   ├── Resource Record Structure
   │   │   └── (Name, Value, Type, TTL)
   │   │
   │   ├── Record Types
   │   │   ├── A (IPv4 Address)
   │   │   ├── NS (Authoritative Name Server)
   │   │   ├── CNAME (Canonical Name)
   │   │   └── MX (Mail Exchange)
   │   │
   │   └── Understanding NS & A Together
   │
   ├── 4.6 DNS Message Format
   │   │
   │   ├── DNS Query & Reply
   │   ├── Header (First 12 Bytes)
   │   │   ├── Transaction ID
   │   │   ├── QR / AA Flags
   │   │   ├── RD / RA Flags
   │   │   └── Section Count Fields
   │   │
   │   └── Message Sections
   │       ├── Question
   │       ├── Answer
   │       ├── Authority
   │       └── Additional
   │
   ├── 4.7 Adding Records to the DNS Database
   │   │
   │   ├── Domain Registrar
   │   ├── TLD DNS Records
   │   │   ├── NS Records
   │   │   └── A Records
   │   │
   │   ├── Authoritative DNS Records
   │   │   ├── Website Records
   │   │   └── Mail Server Records
   │   │
   │   └── Dynamic DNS Updates
   │
   ├── 4.8 DNS Security
   │   │
   │   ├── Distributed Denial of Service (DDoS)
   │   ├── Man-in-the-Middle Attacks
   │   ├── DNS Cache Poisoning
   │   └── DNS Security Extensions (DNSSEC)
   │
   └── 4.9 Practical Tools & Revision
       ├── nslookup
       └── Quick Revision

5. VIDEO STREAMING & CONTENT DISTRIBUTION NETWORKS (CDNs)
   │
   ├── 5.1 Video Streaming Fundamentals
   │   │
   │   ├── Digital Video & Compression
   │   │   ├── Frames & Frame Rate
   │   │   ├── Pixels & Digital Representation
   │   │   └── Compression Trade-offs
   │   │
   │   ├── Bit Rate & Storage
   │   │   ├── Video Bit Rate
   │   │   └── Storage Calculation
   │   │
   │   ├── Throughput & Performance
   │   │   ├── Average End-to-End Throughput
   │   │   ├── Video Bit Rate Requirement
   │   │   └── Bottleneck Link
   │   │
   │   └── Multiple Encodings
   │       ├── Different Bit Rates
   │       └── Different Quality Levels
   │
   ├── 5.2 HTTP Streaming & DASH
   │   │
   │   ├── Traditional HTTP Streaming
   │   │   ├── Video File Delivery
   │   │   ├── Client-Side Buffering
   │   │   └── Playback Workflow
   │   │
   │   ├── Dynamic Adaptive Streaming over HTTP (DASH)
   │   │   ├── Multiple Video Encodings
   │   │   ├── Segmented Video Delivery
   │   │   ├── Manifest File
   │   │   └── HTTP GET Segment Requests
   │   │
   │   ├── Adaptive Bit Rate Selection
   │   │   ├── Measured Bandwidth
   │   │   ├── Buffer Occupancy
   │   │   └── Dynamic Quality Switching
   │   │
   │   └── Traditional HTTP Streaming vs. DASH
   │
   ├── 5.3 Content Distribution Networks (CDNs)
   │   │
   │   ├── Why CDNs Are Necessary
   │   │   ├── Latency & Throughput
   │   │   ├── Repeated Content Transmission
   │   │   └── Single Point of Failure
   │   │
   │   ├── CDN Fundamentals
   │   │   ├── Geographically Distributed Servers
   │   │   ├── Content Replication
   │   │   └── Request Redirection
   │   │
   │   ├── Types of CDNs
   │   │   ├── Private CDN
   │   │   └── Third-Party CDN
   │   │
   │   ├── CDN Server Placement
   │   │   ├── Enter Deep
   │   │   │   ├── ISP Access Networks
   │   │   │   └── Akamai
   │   │   │
   │   │   └── Bring Home
   │   │       ├── Large Deployment Sites / IXPs
   │   │       └── Limelight
   │   │
   │   ├── CDN Content Placement & Caching
   │   │   ├── Push Caching
   │   │   │   ├── Proactive Distribution
   │   │   │   └── Demand Prediction
   │   │   │
   │   │   ├── Pull Caching
   │   │   │   ├── On-Demand Retrieval
   │   │   │   └── Cache Population
   │   │   │
   │   │   └── Cache Management
   │   │       ├── Cache Hit / Cache Miss
   │   │       ├── Streaming During Cache Miss
   │   │       └── Cache Eviction
   │   │
   │   └── CDN Request Routing
   │       ├── DNS-Based Redirection
   │       │   └── NetCinema & KingCDN Example
   │       │
   │       └── CDN Cluster Selection
   │           ├── Geographical Proximity
   │           ├── Real-Time Performance Measurement
   │           └── Delay & Packet Loss
   │
   └── 5.4 Industry Case Studies
       │
       ├── Akamai
       │   ├── Enter Deep Architecture
       │   ├── Content Replication & Placement
       │   └── Redirection Service
       │
       ├── Google
       │   ├── Large-Scale Data Centres
       │   ├── Google Global Cache (GGC)
       │   ├── Private WAN (B4)
       │   └── Google Cloud Infrastructure
       │
       ├── Netflix Open Connect
       │   ├── Amazon Cloud Responsibilities
       │   ├── Private CDN Infrastructure
       │   ├── Push Caching
       │   ├── Video Delivery Workflow
       │   └── Adaptive Streaming
       │
       └── YouTube
           ├── Google's Private CDN
           ├── Pull Caching
           ├── DNS-Based Redirection
           ├── RTT-Based Cluster Selection
           └── Video Upload & Processing

6. SOCKET PROGRAMMING
   │
   ├── 6.1 Network Application Fundamentals
   │   │
   │   ├── Client-Server Programs
   │   ├── Processes & Sockets
   │   ├── Open vs. Proprietary Applications
   │   ├── Transport Protocol Selection
   │   └── Socket Addressing
   │       ├── IP Address
   │       └── Port Number
   │
   ├── 6.2 UDP Socket Programming
   │   │
   │   ├── UDP Application Workflow
   │   │   ├── Client Socket Creation
   │   │   ├── Server Binding
   │   │   ├── Message Transmission
   │   │   └── Server Response
   │   │
   │   ├── UDP Client Implementation
   │   ├── UDP Server Implementation
   │   └── Essential UDP Functions
   │       ├── socket()
   │       ├── bind()
   │       ├── sendto()
   │       ├── recvfrom()
   │       └── close()
   │
   ├── 6.3 TCP Socket Programming
   │   │
   │   ├── TCP Connection Establishment
   │   │   ├── Three-Way Handshake
   │   │   ├── Client Connection
   │   │   └── Server Connection Acceptance
   │   │
   │   ├── TCP Server Sockets
   │   │   ├── Welcoming Socket
   │   │   └── Connection Socket
   │   │
   │   ├── TCP Client Implementation
   │   ├── TCP Server Implementation
   │   ├── Essential TCP Functions
   │   │   ├── socket()
   │   │   ├── bind()
   │   │   ├── listen()
   │   │   ├── connect()
   │   │   ├── accept()
   │   │   ├── send() / recv()
   │   │   └── close()
   │   │
   │   └── UDP vs. TCP Socket Programming
   │       ├── Socket Types
   │       ├── Connection Management
   │       ├── Data Transmission
   │       └── Message Boundaries
   │
   ├── 6.4 QUIC Socket Programming
   │   │
   │   ├── QUIC Overview
   │   ├── Connection Establishment
   │   ├── QUIC Streams & Multiplexing
   │   │   ├── Stream IDs
   │   │   ├── Independent Streams
   │   │   └── Stream-Level Ordering
   │   │
   │   ├── HTTP/3 & QUIC API
   │   └── TCP vs. QUIC
   │       ├── Underlying Protocol
   │       ├── Handshake & Encryption
   │       ├── Data Organisation
   │       └── Application Interface
   │
   └── 6.5 Revision
       ├── Essential Concepts
       └── Active Recall

```


## 2.1 Principles of Network Application Protocol

Network applications are the raisons d’être of a computer network.
Confining application software to the end systems, has facilitated the rapid development and deployment of a vast array of network applications.
### 2.1.1 Network Applications Architectures

#### 1. Client-Server Architecture

A **dedicated server** provides services or resources to multiple clients. Clients communicate with the server through requests and responses rather than directly with one another.

- **Server Address:** Typically accessible through a well-known IP address or domain name.
- **Examples:** Generative AI platforms, social media and email services.

#### 2. Peer-to-Peer (P2P) Architecture

P2P architecture has minimal reliance on dedicated servers. Instead, **peers (intermittently connected hosts) communicate directly and share resources.** Each peer can act as both a client and a server.

- **Example:** BitTorrent.
- **Self-Scalability:** Each new peer contributes additional service capacity by sharing resources with other peers, making P2P cost-effective.
- **Challenges:** Decentralisation introduces challenges related to security, performance and reliability.

### 2.1.2 Process Communication

#### 1. Process

- A **process** is a program running on an end system (host).
- Network applications communicate through processes running on different end systems.

#### 2. Communication Between Processes

- Processes running on different end systems exchange **messages** over a computer network.
- The process sending the message is the **sending process**, while the process receiving it is the **receiving process**.

#### 3. Socket: Communication Interface

- A **socket** is a software interface through which an application process sends and receives messages over a network.
- It acts as a **door** between the application process and the transport layer.
- Sockets provide the **Application Programming Interface (API)** used to develop network applications.

![Socket Communication](https://lh3.googleusercontent.com/pw/ADCreHfjdzN47NUqgVF6Leej5qKJLDdzI8ZtOIy4Gbq0EoANrQ8oLeWTBbPJ8_oCehHJG19bSWgldXa86Lw0hEMNjGrGleqJBJijilrs61lEfjnfH26Fy_3VD2Qe_voulh7kOk_Q0Fk0nfvo490o_3tOK-zZ=w1920-h940-s-no)

#### 4. Addressing Processes

To deliver a message to the correct receiving process, the sender needs two identifiers:

- **IP Address:** Identifies the destination host.
- **Port Number:** Identifies the destination application endpoint (receiving socket) on that host.

#### 5. Port Numbers

- Port numbers allow the transport layer to deliver incoming data to the appropriate socket.
- Popular network applications use standardised, well-known port numbers.

| Application | Port Number |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| SMTP | 25 |

### 2.1.3 Choosing a Transport-Layer Protocol

When developing a network application, the transport protocol must provide services that meet the application's communication requirements. The choice depends on reliability, throughput, timing and security.

#### Application Requirements

Four primary requirements influence transport-layer selection:

- **Reliable Data Transfer:** Ensures data is delivered correctly, completely and in order. Essential for file transfers and email, whereas multimedia applications may tolerate some packet loss.
- **Throughput:** The rate at which data is delivered from sender to receiver. Bandwidth-intensive applications require sufficient throughput.
- **Timing:** Concerns delay (latency) and jitter (variation in packet arrival times). Low latency is essential for real-time applications such as Internet telephony, video conferencing and multiplayer gaming.
- **Security:** Protects communication through encryption (confidentiality), data integrity and endpoint authentication.

**Important:** Application requirements influence transport selection, but the application protocol and its version often determine which transport protocol is used.

### 2.1.4 Transport Services (TCP & UDP)
#### TCP vs UDP

The two fundamental transport protocols traditionally introduced in the Internet architecture are TCP and UDP. They provide different communication services.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery | No delivery guarantee |
| Ordering | Preserves byte order | No ordering guarantee |
| Data Transfer | Continuous byte stream | Independent datagrams |
| Retransmission | Supported | Not built in |
| Flow Control | Yes | No built-in mechanism |
| Congestion Control | Yes | No built-in mechanism |
| Header Size | Minimum 20 bytes | 8 bytes |

- **TCP:** Prioritises reliable and ordered data delivery through acknowledgements, retransmissions, flow control and congestion control.
- **UDP:** Provides lightweight datagram communication with minimal protocol overhead, without built-in reliability, ordering or retransmission.

**Important distinction:**
- **TCP (Byte Stream):** Delivers a continuous stream of bytes and does not preserve application message boundaries.
- **UDP (Datagrams):** Transfers independent messages and preserves their individual boundaries, but does not guarantee their delivery or order.

#### Services Not Guaranteed by TCP or UDP

Neither TCP nor UDP guarantees:

- **Throughput:** A specific minimum data delivery rate.
- **Timing:** A specific delivery delay or maximum jitter.

The Internet follows a **best-effort delivery model**, meaning that packet delivery, throughput and timing are not guaranteed.

#### Transport Layer Security (TLS)

- **TLS (Transport Layer Security)** is a security protocol that protects communication between applications.
- It provides three important security services:
  - **Confidentiality:** Encrypts transmitted data.
  - **Data Integrity:** Detects unauthorised modification of transmitted data.
  - **Endpoint Authentication:** Verifies the identity of communicating endpoints, commonly the server.
- Applications use TLS libraries to establish secure communication. TLS is a separate protocol, not an enhancement to TCP.

**Protocol stacks:**

- Traditional HTTPS: HTTP → TLS → TCP → IP
- HTTP/3: HTTP/3 → QUIC (integrates TLS 1.3 security) → UDP → IP

#### Application Protocols and Their Underlying Transport Protocols

| Application | Protocol | Transport | Purpose |
|---|---|---|---|
| Email | SMTP, IMAP, POP3 | TCP | Sending and retrieving emails |
| Web | HTTP/1.1, HTTP/2 | TCP | Web communication |
| Modern Web | HTTP/3 | QUIC over UDP | Modern web communication |
| Domain Resolution | DNS | UDP (usually), TCP | Resolves domain names into IP addresses |
| File Transfer | FTP | TCP | Transfers files |
| Secure File Transfer | SFTP | TCP (SSH) | Secure file transfer |
| Remote Access | SSH | TCP | Secure remote access |
| IP Configuration | DHCP | UDP | Automatically assigns IP configuration |
| Time Synchronisation | NTP | UDP | Synchronises system clocks |
| Voice Communication | RTP | UDP (typically) | Carries real-time audio/video |
| Call Signalling | SIP | UDP, TCP or TLS | Establishes multimedia sessions |
| Video Streaming | HTTP / DASH | TCP or QUIC over UDP | Delivers streaming content |
| Network Management | SNMP | UDP (typically) | Monitors network devices |

**Note:** The transport protocol depends on the application protocol and its version. For example, HTTP/1.1 and HTTP/2 use TCP, whereas HTTP/3 uses QUIC over UDP.

#### QUIC: A Modern Transport Protocol

- **QUIC** is a modern transport protocol built over UDP.
- It provides:
  - Reliable data delivery and retransmission.
  - Congestion control and flow control.
  - Multiple independent communication streams.
  - Integrated TLS 1.3 security.
- **HTTP/3** uses QUIC instead of TCP as its underlying transport protocol.

#### Important Concepts for Networking Interviews

**1. Why does DNS use UDP when TCP is reliable?**
- UDP has lower protocol overhead and is suitable for short request-response exchanges.
- DNS also uses TCP when required, such as for zone transfers and certain large responses.

**2. Why does VoIP typically use UDP?**
- Timely delivery is more important than retransmitting lost packets.
- Receiving an old audio packet late may be less useful than receiving the next packet on time.

**3. How does HTTP/3 provide reliability over UDP?**
- HTTP/3 uses QUIC, which implements reliability, retransmission, flow control and congestion control over UDP.
- QUIC also integrates TLS 1.3 security.

---

### 2.1.5 Application-Layer Protocol

Defines how application processes running on different end systems communicate.

#### Four Components of an Application-Layer Protocol

| Component         | Description                                                            | Example                                             | Key Question                           |
| ----------------- | ---------------------------------------------------------------------- | --------------------------------------------------- | -------------------------------------- |
| **Message Types** | Defines types of messages exchanged between processes.                 | HTTP Request, HTTP Response                         | What messages are exchanged?           |
| **Syntax**        | Defines message structure, fields, order, delimiters and data formats. | `GET /index.html HTTP/1.1`                          | How are messages structured?           |
| **Semantics**     | Defines the meaning and interpretation of message fields and values.   | `GET` = Retrieve resource; `404` = Not Found        | What does each field mean?             |
| **Rules**         | Defines when and how processes send messages and respond.              | Client sends HTTP request; server returns response. | When and how do processes communicate? |



---

---


### 2.3.5 HTTP/2

> The primary goals for HTTP/2 are to reduce perceived latency by enabling request and response multiplexing over a single TCP connection, provide request prioritization and server push, and provide efficient compression of HTTP header fields.

- **HTTP/2 Motivation:** HTTP/1.1's persistent TCP connections caused HOL blocking. Browsers used multiple parallel TCP connections to work around this issue.

> Head of Line (HOL) blocking: occurs when a web page has a large video clip and numerous small objects. With a slow bottleneck link, the video clip causes delays for small objects queued behind it. 

- **HTTP/2 Solution (Framing):** Reduces the need for parallel TCP connections by breaking messages into frames and interleaving them, significantly reducing user perceived delay. Includes binary frame encoding for efficiency.

> The ability to break down an HTTP message into independent frames, inter leave them, and then reassemble them on the other end is the single most important enhancement of HTTP/2.

- **Message Prioritization:** Developers assign weights (1-256) to messages, and the server prioritizes higher weight responses. Clients can specify message dependencies.
- **Server Push:** Enables sending additional objects to the client without explicit requests, reducing latency.
- **HTTP/3 and QUIC:** QUIC, a new transport protocol over UDP and supports features like message multiplexing, is used for HTTP/3. This streamlined design incorporates HTTP/2 features and leverages QUIC's advantages.



---


## 2.2 Application Layer Protocol: Web and HTTP
### 2.2.1 Overview of HTTP (HyperText Transfer Protocol)

#### 1. Introduction and Architecture

- **HTTP:** An application-layer protocol that enables communication between web clients and servers through a **request-response model**.
- Defines the structure of HTTP messages and how they are exchanged.
- **HTTP Client:** Usually a web browser that sends requests and receives responses.
- **HTTP Server:** Hosts web resources and responds to client requests.
	- **Examples:** Apache, Nginx and Microsoft IIS (web servers).
- **Applications:** Web browsing, video streaming, social media and smartphone apps.

#### 2. Web Pages, Objects and URLs

- **Web Page:** A document consisting of multiple objects.
- **Object:** An individually addressable resource, such as an HTML file, image, JavaScript file, CSS stylesheet or video.
- Most webpages contain a **base HTML file** that references other objects through their URLs.
- **Example:** One HTML file and five JPEG images make up six objects.

- **URL (Uniform Resource Locator):** Identifies a web resource and its location on a server.
	Example: `http://www.someSchool.edu/someDepartment/picture.gif`

| Component | Value                         | Purpose                 |
| --------- | ----------------------------- | ----------------------- |
| Scheme    | `http`                        | Specifies the protocol  |
| Hostname  | `www.someSchool.edu`          | Identifies the server   |
| Pathname  | `/someDepartment/picture.gif` | Identifies the resource |

#### 3. HTTP Communication and Statelessness

**Request-Response Workflow:**

1. Browser requests the base HTML file from the server.
2. Server returns an HTTP response containing the HTML.
3. Browser parses the HTML and identifies referenced objects.
4. Browser sends additional HTTP requests to retrieve those objects.
5. Browser assembles and displays the webpage.

**HTTP and Transport Layer:**

- HTTP/1.0, HTTP/1.1 and HTTP/2 use TCP.
- Client and server exchange HTTP messages through socket interfaces.
- TCP provides reliable, ordered data delivery and handles retransmission and data loss.
- HTTP relies on lower layers for reliable data transfer rather than handling packet loss itself.

**HTTP Is Stateless:**

- **Stateless Protocol:** Each request is processed independently, without inherently requiring information about previous requests.
- The server does not inherently remember previous client requests.
- **Cookies and sessions** allow applications to maintain user-specific state across HTTP requests.

#### 4. Evolution of HTTP

| Version | Transport | Key Features |
|---|---|---|
| HTTP/1.0 | TCP | Basic request-response communication |
| HTTP/1.1 | TCP | Persistent connections |
| HTTP/2 | TCP | Multiplexing and header compression |
| HTTP/3 | QUIC over UDP | Multiplexing and reduced connection-establishment latency |

**Remember:** HTTP is an application-layer protocol. TCP and QUIC provide its underlying transport services.
### 2.2.2 Non-Persistent and Persistent HTTP Connections

HTTP uses TCP (HTTP/1.1 and HTTP/2) to establish communication between clients and servers. TCP connections can be managed in two ways:-

#### 1. Non-Persistent HTTP

- **Definition:** A separate TCP connection is established for each requested object and closed after its response is delivered.
- **Working:**
  1. Client establishes a TCP connection with the server.
  2. Client sends an HTTP request.
  3. Server returns the requested object.
  4. TCP connection is closed.
  5. A new connection is established for the next object.

- **Limitation:** Each object requires a separate TCP connection, increasing connection-establishment overhead and response time.

#### 2. Persistent HTTP

- **Definition:** A single TCP connection remains open and is reused to exchange multiple HTTP requests and responses.
- **Working:**
  1. Client establishes a TCP connection with the server.
  2. Client sends an HTTP request.
  3. Server returns the requested object.
  4. The connection remains open for subsequent requests.
  5. Connection closes when no longer needed or when timed out.

- **Advantage:** Reduces repeated TCP connection-establishment overhead, improving communication efficiency.
#### Comparison

![[QHkt0PqDNfyosAO1WYDWES-Y99KivkbA6n4tNXzmRufpPau1uoyv7clm52GWqzSreCWUB1DeGfWjDzRfCoQ6CwxZaeRC5uXnMOSiAseXFx9WstMkbzPvsznoafDZj3VCCVr3Oiz2Hu3gPJ-KzZx5SogKydh19eJFKYBdW6dJD8CcnKSG-4efNwWtTMShuxWk 1.jpeg]]

| Feature            | Non-Persistent HTTP | Persistent HTTP             |
| ------------------ | ------------------- | --------------------------- |
| TCP Connections    | One per object      | Reused for multiple objects |
| Connection Closure | After each response | Remains open                |
| Overhead           | Higher              | Lower                       |
| Response Time      | Generally higher    | Generally lower             |
| Efficiency         | Less efficient      | More efficient              |

#### 3. Round-Trip Time (RTT)

- **RTT:** Time taken for a small packet to travel from sender to receiver and for its acknowledgement or response to return.
- **Non-Persistent HTTP:** Approximately 2 RTTs are required to request and receive an object:
  - 1 RTT for TCP connection establishment.
  - 1 RTT for sending the HTTP request and receiving the beginning of the response.
  - Plus object transmission time.

- **Persistent HTTP:** Reuses the established TCP connection, eliminating repeated TCP handshakes for subsequent objects.

**Key Takeaway:** Non-persistent HTTP creates a new TCP connection for every object, whereas persistent HTTP reuses an existing connection for multiple objects.


### 2.2.3 HTTP Message Format

HTTP messages consist of a start line, header fields, a blank line and an optional message body.

#### 1. HTTP Request Message

An HTTP request is sent by a client to a server to request a resource or perform an operation.

**Structure:**
1. **Request Line:** Contains the method, URL (request target) and HTTP version.
2. **Header Fields:** Provide additional information about the request.
3. **Blank Line:** Separates headers from the message body.
4. **Message Body (Optional):** Contains data sent to the server.

**Example:**

    GET /index.html HTTP/1.1
    Host: www.example.com
    User-Agent: Chrome
    Accept: text/html

- **GET:** Requests a resource from the server.
- **Host:** Specifies the destination hostname.
- **User-Agent:** Identifies the client software.
- **Accept:** Specifies the content types the client can accept.

#### 2. HTTP Response Message

An HTTP response is sent by the server to the client after processing its request.

**Structure:**
1. **Status Line:** Contains the HTTP version, status code and reason phrase.
2. **Header Fields:** Provide information about the response.
3. **Blank Line:** Separates headers from the message body.
4. **Message Body (Optional):** Contains the requested resource or response data.

**Example:**

    HTTP/1.1 200 OK
    Date: Fri, 20 Nov 2026 10:00:00 GMT
    Content-Type: text/html
    Content-Length: 1256

    <html>...</html>

- **200 OK:** Indicates successful request processing.
- **Content-Type:** Specifies the media type of the response body.
- **Content-Length:** Specifies the response body size in bytes.

#### 3. Common HTTP Methods

| Method | Purpose                                              |
| ------ | ---------------------------------------------------- |
| GET    | Retrieves a resource                                 |
| POST   | Submits data to the server                           |
| HEAD   | Retrieves response headers without the response body |
| PUT    | Creates or replaces a resource                       |
| PATCH  | Partially modifies a resource                        |
| DELETE | Deletes a resource                                   |

#### 4. HTTP Status Codes

Status codes indicate the result of processing an HTTP request.

| Code Range | Category | Meaning |
|---|---|---|
| 1xx | Informational | Request received; processing continues |
| 2xx | Success | Request successfully processed |
| 3xx | Redirection | Further action required |
| 4xx | Client Error | Problem with the request |
| 5xx | Server Error | Server failed to fulfil the request |

**Common Examples:**
- `200 OK` – Request successful.
- `301 Moved Permanently` – Resource has a new permanent URL.
- `400 Bad Request` – Invalid request.
- `404 Not Found` – Requested resource not found.
- `500 Internal Server Error` – Unexpected server error.

**Key Takeaway:**
- Request messages communicate what the client wants.
- Response messages communicate the result and return the requested data or other response content.

### 2.2.4 User-Server Interaction: Cookies

#### 1. What Are Cookies?

- **Cookie:** A small piece of data stored by the browser and exchanged with a website through HTTP headers.
- Cookies allow websites to recognise returning users and maintain state across multiple HTTP requests.
- They enable features such as login sessions, shopping carts and user preferences.

<img src="https://lh3.googleusercontent.com/pw/ADCreHfFwZxxD_q6lNIW4MotRBCCUUmdnTTAst3aa9ByyF1GoQxQGr9oMpd-3hudmL_VvIqWZhb9sF4Dsw3YYeV3N38qe-HBB9afByGpuvPj1gSfGeATqwiuckHdhRVluCOM_E_NXmqLYBN82wpku2x_BUd1=w1326-h1130-s-no" width="620" height="630">
#### 2. Four Components of Cookie Technology

1. **HTTP Response Header:** The server sends a `Set-Cookie` header to create or update a cookie.
2. **HTTP Request Header:** The browser sends the stored cookie back through the `Cookie` header in subsequent matching requests.
3. **Browser Storage:** The browser stores and manages cookies on the user's device.
4. **Server-Side Database:** The website can use the cookie's identifier to retrieve the user's session information from its database.

#### 3. How Cookies Work

1. User visits a website for the first time.
2. Server generates a unique identifier and sends it through a `Set-Cookie` response header.
3. Browser stores the cookie.
4. On subsequent requests to that website, the browser automatically includes the cookie in the HTTP request header.
5. Server uses the identifier to recognise the session and retrieve associated user information.

**Example:**

Server response:
`Set-Cookie: session_id=abc123`

Subsequent browser request:
`Cookie: session_id=abc123`

#### 4. Applications of Cookies

- **Authentication:** Maintains login sessions.
- **Shopping Carts:** Remembers items added by users.
- **Personalisation:** Stores user preferences.
- **Tracking:** Helps websites track browsing activity.

#### 5. Cookies and HTTP Statelessness

- HTTP remains a stateless protocol.
- Cookies allow applications to maintain state across otherwise independent HTTP requests.
- The server uses cookie identifiers to associate requests with previously established sessions.

**Key Takeaway:** HTTP is stateless by design, whereas cookies enable stateful user interactions.


### 2.2.5 Browser Caching

#### 1. Introduction

- **Browser caching** is a technique in which a web browser stores copies of recently requested web objects (images, CSS, JavaScript, HTML, etc.) locally.
- When the user requests an object again, the browser checks its local cache before contacting the web server.
- If a valid, fresh copy exists, the browser can use it immediately without sending another HTTP request.

#### 2. Why Browser Caching?

Without caching:
- The browser must request the object from the server.
- With a TCP connection already established, the request-response process generally takes **1 RTT**.
- Establishing a new TCP connection and then requesting an object takes approximately **2 RTTs**, excluding other delays.

With caching:
- The browser can retrieve the object from its local cache.
- No network request is required when the cached object is still fresh.
- The retrieval delay can therefore be close to zero from a network perspective.

**Benefits:**
1. Reduces user-perceived page loading time.
2. Reduces HTTP traffic over the Internet.
3. Reduces the load on web servers.

#### 3. The Cache Freshness Problem

**Problem:** How does the browser know whether its locally cached object is still identical to the version stored on the web server?

- Some objects, such as images, CSS and JavaScript files, change infrequently.
- Other objects, such as frequently updated web content, may change regularly.
- Using an outdated cached object can result in displaying stale content.

HTTP provides caching mechanisms that allow the browser and server to manage this problem.

#### 4. HTTP Caching Mechanisms

##### A. Cache-Control

- An HTTP **response header** that tells the browser how an object should be cached and for how long.

| Directive | Meaning | Example |
|---|---|---|
| `no-store` | Do not store the response in the cache. | `Cache-Control: no-store` |
| `max-age=3600` | The response can be considered fresh for 3600 seconds (1 hour). | `Cache-Control: max-age=3600` |
| `no-cache` | The response may be stored, but must be revalidated before reuse. | `Cache-Control: no-cache` |

**Important distinction:**
- `no-store` → Do not cache the response.
- `no-cache` → Cache is allowed, but check freshness with the server before reuse.

##### B. Conditional GET

- A **Conditional GET** is an HTTP GET request that includes an additional condition.
- It allows the browser to ask the server whether its cached copy is still up-to-date.
- The server sends the complete object only if the cached version is outdated.

**Purpose:** Avoid transferring an object that the browser already possesses.

 **If-Modified-Since Header**
- `If-Modified-Since` is an HTTP request header used in Conditional GET requests.
- It tells the server the date and time associated with the cached object's last modification or retrieval.
- The server checks whether the object has been modified since that date.

**Example:**

```http
GET /fruit/kiwi.jpg HTTP/1.1
Host: www.exotiquecuisine.com
If-Modified-Since: Fri, 13 Sep 2024 09:23:24
```

##### **Server Responses to Conditional GET**

The server can return two possible responses:

|Condition|HTTP Status Code|Server Action|
|---|---|---|
|Object has not been modified|`304 Not Modified`|Sends response headers without the requested object body.|
|Object has been modified|`200 OK`|Sends the updated object in the response body.|

##### **Case 1: Object Not Modified**

**Server Response:**

```http
HTTP/1.1 304 Not Modified
Date: Fri, 8 Nov 2024 12:07:29
Server: Apache/2.4.62 (Unix)
```

- The server responds with `304 Not Modified`.
    
- The response does not contain the requested object's body.
    
- The browser uses its existing cached copy.
    
- This saves bandwidth because the object does not need to be transferred again.


##### **Case 2: Object Modified**

- If the server determines that the object has changed since the specified date:

- It responds with `200 OK`.
    
- It includes the updated object in the response body.
    
- The browser updates its cached copy.


#### **5. Conditional GET Workflow**

1. Browser requests an object from the web server.
    
2. Server sends the requested object.
    
3. Browser stores the object in its local cache.
    
4. User requests the same object again.
    
5. Browser checks the cached object's freshness.
    
6. If the cached object requires revalidation, the browser sends a Conditional GET with `If-Modified-Since`.
    
7. Server checks whether the object has changed.

**Two possible outcomes:**

- **Not modified:** Server responds with `304 Not Modified`. Browser uses its existing cached copy.
- **Modified:** Server responds with `200 OK` and sends the updated object.


---



### 2.2.6 HTTP/2

#### 1. Introduction

- Standardized in **2015 (RFC 7540)**.
- Designed to improve webpage loading speed and network efficiency.
- Uses a single TCP connection to carry multiple HTTP streams.

**Important:** HTTP/2 does not change HTTP methods (GET, POST), URLs, status codes or headers. It changes how HTTP messages are formatted and transported.

#### 2. Why Was HTTP/2 Needed?

A webpage contains multiple objects, such as HTML, CSS, JavaScript, images and videos.

**Problem with HTTP/1.1:**
- Sending multiple objects over one connection could cause **Head-of-Line (HOL) blocking**.
- A large response could delay smaller responses waiting behind it.
- Browsers worked around this by opening multiple parallel TCP connections.
- However, multiple connections increased server overhead and could obtain a disproportionate share of network bandwidth.

**HTTP/2 introduced four major improvements to address these inefficiencies.**

#### 3. Four Major Improvements in HTTP/2

#### 3.1 Multiplexing

**Problem:** Smaller objects could be delayed while a large response was being transmitted.

**Solution:**
- HTTP/2 breaks messages into smaller units called **frames**.
- Frames from different streams are interleaved over a single TCP connection.
- The receiver reassembles the frames into their original messages.

**Benefit:** Multiple requests and responses can make progress concurrently without waiting for an entire large response to finish.

**Key terms:**
- **Frame:** Small unit of HTTP/2 communication.
- **Stream:** Independent sequence of frames associated with an HTTP exchange.
- **Multiplexing:** Interleaving multiple streams over one connection.
- **Binary framing:** HTTP/2 uses binary frames instead of HTTP/1.1's textual message format.

#### 3.2 Request Prioritization

**Problem:** Not all webpage resources are equally important. For example, CSS may be needed immediately, while a video may not.

**Solution:**
- Clients can indicate the relative priority of different streams.
- Under the original HTTP/2 specification, streams could have weights from 1 to 256.
- Servers can use this information to schedule important resources first.

**Benefit:** Important resources can receive transmission preference.

#### 3.3 Server Push

**Problem:** After receiving HTML, the browser must discover additional resources and request them separately.

**Solution:**
- The server can proactively send additional resources without waiting for separate client requests.
- Example: The server sends the required CSS file along with the HTML response.

**Benefit:** Reduces waiting time associated with additional requests.

#### 3.4 Header Compression

**Problem:** HTTP headers contain repeated information, such as cookies and metadata, increasing the amount of data transmitted.

**Solution:**
- HTTP/2 uses **HPACK** to compress header fields.

**Benefit:** Reduces transmission overhead and improves efficiency.

#### 4. HTTP/2: How Everything Works Together

Consider a webpage containing HTML, CSS, JavaScript, images and video.

1. Browser sends requests over a TCP connection.
2. HTTP/2 divides messages into frames.
3. Frames from different streams are interleaved (Multiplexing).
4. Important resources can receive higher priority (Prioritization).
5. Server can proactively send additional resources (Server Push).
6. Header fields are compressed using HPACK (Header Compression).
7. Client reassembles the frames and processes the responses.

#### 5. Limitation: TCP-Level HOL Blocking

HTTP/2 reduces application-level HOL blocking but does not eliminate TCP-level HOL blocking.

- HTTP/2 uses TCP, which delivers data in order.
- If a TCP packet is lost, subsequent data on the connection may be delayed until the missing data is retransmitted.
- This can affect multiple HTTP/2 streams sharing the connection.

**HTTP/3 addresses this limitation using QUIC over UDP**, which supports independent streams.

#### 6. HTTP/1.1 vs HTTP/2

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Message format | Text-based | Binary framing |
| Multiplexing | No | Yes |
| Connections | Multiple commonly used | One TCP connection can carry multiple streams |
| Prioritization | No HTTP/2-style mechanism | Supported |
| Server Push | No | Supported |
| Header compression | No HPACK | HPACK |

#### 7. Quick Revision

| Concept | Purpose |
|---|---|
| Multiplexing | Transmit multiple streams over one connection |
| Framing | Divide messages into smaller frames |
| Prioritization | Give important resources preference |
| Server Push | Send resources without waiting for separate requests |
| HPACK | Compress HTTP header fields |
| HOL Blocking | Delay caused by earlier data blocking later data |

**Central Idea:** HTTP/2 improves web performance by transmitting multiple resources efficiently over a single TCP connection, prioritizing important resources, proactively sending resources and reducing header overhead.
### 2.2.7 HTTP/3 and QUIC

#### 1. Introduction

- HTTP/3 was standardized in **2022 (RFC 9114)**.
- Unlike HTTP/1.1 and HTTP/2, HTTP/3 does not use TCP.
- It uses **QUIC**, which runs over UDP.
- Its goal is to improve performance, security and reliability.

#### 2. What is QUIC?

- QUIC stands for **Quick UDP Internet Connections**.
- Standardized in 2021 (RFC 9000).
- QUIC uses UDP to send and receive packets.
- It adds features such as reliable data transfer, encryption, congestion control and independent streams.

**Is QUIC a third transport-layer protocol?**

- Strictly speaking, the Internet still has two transport protocols: TCP and UDP.
- QUIC is an application-layer sublayer built over UDP.
- However, application developers can use QUIC sockets just like TCP or UDP sockets.
- Therefore, from a developer's perspective, QUIC behaves like a transport protocol.

#### 3. Why Was QUIC Needed?

There were two major problems with the TCP-based HTTP architecture.

##### 3.1 Slow Connection Establishment

**Problem:**

Traditional HTTPS (HTTP + TLS over TCP) requires two handshakes:

1. TCP handshake to establish the connection.
2. TLS handshake to establish encryption.

This increases connection setup time and latency.

**QUIC Solution:**

- QUIC integrates TLS 1.3 directly into its connection establishment.
- Connection setup and encryption setup happen together.
- This reduces the handshake to one round trip (1-RTT).

**0-RTT:**
- When a returning client reconnects, QUIC can use previously stored session and encryption parameters.
- It can send data immediately without waiting for a full handshake.

**Benefit:** Faster connection establishment and reduced latency.

##### 3.2 TCP Head-of-Line (HOL) Blocking

**Problem with HTTP/2:**

- HTTP/2 supports multiplexing multiple streams over one TCP connection.
- However, TCP delivers data in order.
- If a packet is lost, TCP must recover the missing data before delivering subsequent data.
- This can delay all HTTP/2 streams, even those that do not depend on the lost packet.

**QUIC Solution:**

- QUIC uses UDP instead of TCP.
- It implements reliable data transfer independently for each stream.
- If a packet belonging to one stream is lost, only that stream is affected.
- Other streams can continue transferring data.

**Benefit:** Prevents packet loss in one stream from blocking other streams.

#### 4. QUIC Services

QUIC provides services similar to TCP, along with additional capabilities.

| Service | Purpose |
|---|---|
| Connection-oriented | Establishes a connection before communication |
| Reliable data transfer | Ensures transmitted data is eventually delivered |
| Congestion control | Regulates transmission according to network conditions |
| Flow control | Prevents overwhelming the receiver |
| Built-in encryption | Integrates TLS 1.3 |
| Independent streams | Packet loss in one stream does not block other streams |
| 0-RTT | Allows faster reconnection for returning clients |
| Connection migration | Maintains connections when a client's IP address changes |

#### 5. Connection Migration

**Problem:**
- A mobile user may switch from Wi-Fi to cellular data.
- This can change the device's IP address.
- Traditional connections may need to be re-established.

**QUIC Solution:**
- QUIC supports connection migration.
- It can maintain an existing connection even when the client's IP address changes.

**Benefit:** More stable connectivity for mobile users.

#### 6. HTTP/3: Running HTTP over QUIC

- HTTP/3 uses QUIC instead of TCP.
- HTTP/1.1 and HTTP/2 use TCP.
- HTTP/3 uses a persistent QUIC connection.
- It retains HTTP's basic message semantics.

**HTTP/3 benefits from QUIC features:**
1. Faster connection establishment.
2. Built-in encryption.
3. Independent multiplexed streams.
4. Prioritization.
5. Connection migration.

#### 7. HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Underlying protocol | TCP | TCP | QUIC over UDP |
| Multiplexing | No | Yes | Yes |
| Binary framing | No | Yes | Yes |
| Header compression | No HPACK | HPACK | QPACK |
| TCP-level HOL | Yes | Yes | Avoided |
| Built-in TLS | No | No | Yes, through QUIC |
| Independent streams | No | No (at TCP delivery level) | Yes |

#### 8. Key Takeaways

- **QUIC:** Application-layer protocol built over UDP.
- **1-RTT:** Combines connection and encryption setup into one round trip.
- **0-RTT:** Allows returning clients to send data immediately using stored session parameters.
- **Independent streams:** Packet loss in one stream does not block other streams.
- **Connection migration:** Maintains connections when a client's IP changes.
- **HTTP/3:** Uses QUIC instead of TCP.

**Central Idea:**

HTTP/2 introduced multiplexing but still suffered from TCP-level HOL blocking and separate TCP/TLS handshakes.

HTTP/3 uses QUIC over UDP to provide independent streams, faster connection establishment, built-in encryption and connection migration.


## 2.3 Application Layer Protocol: SMTP

### 1. E-mail Architecture

The Internet e-mail system consists of three major components:

1. **User Agents (UA):** Applications used to compose, send, receive and manage e-mails. Examples: Gmail, Outlook and Apple Mail.
2. **Mail Servers:** Maintain users' mailboxes and manage incoming and outgoing messages.
3. **SMTP (Simple Mail Transfer Protocol):** Transfers e-mails between mail servers.

### Mail Servers

A mail server performs the following functions:
- Stores incoming messages in recipients' mailboxes.
- Maintains outgoing message queues.
- Authenticates users using usernames and passwords.
- Transfers messages to other mail servers.
- Handles unsuccessful delivery attempts.

**Outgoing Message Queue:** Suppose Rahul in Lucknow sends an e-mail to Priya in Bengaluru, but Priya's mail server is unavailable. Rahul's mail server stores the message in its outgoing queue and retries delivery, typically every 30 minutes. If delivery fails for several days, the server removes the message and notifies Rahul.

Every mail server runs both:
- **SMTP Client:** Sends messages to other mail servers.
- **SMTP Server:** Receives messages from other mail servers.

---

### 2. How an E-mail Travels

Consider Rahul sending an e-mail to Priya.

![[Rahul and Priya’s Email Flow.png]]


### Stage 1: Submission
Rahul composes an e-mail using his User Agent and clicks Send. His User Agent submits the message to his mail server using SMTP or HTTP. The message enters the outgoing queue.

### Stage 2: Transfer
Rahul's mail server acts as an SMTP client and establishes a TCP connection with Priya's mail server. The message is transferred and deposited in Priya's mailbox.

### Stage 3: Retrieval
Priya accesses her mailbox through her User Agent using HTTP or IMAP.

**Communication Flow:**

    Rahul's User Agent
           |
       SMTP / HTTP
           |
           v
    Rahul's Mail Server
           |
        SMTP (TCP)
           |
           v
    Priya's Mail Server
           |
     Priya's Mailbox
           |
       HTTP / IMAP
           |
           v
    Priya's User Agent

**Why two-step delivery?**

The sender's User Agent typically does not communicate directly with the recipient's mail server. First depositing the message in the sender's mail server provides an outgoing queue and allows repeated delivery attempts if the destination is unavailable. The sender's device need not remain online. If the sender's own mail server is unavailable, the sender must approach the system administrator.

SMTP normally establishes a direct connection between the two mail servers, without intermediate mail servers in the textbook's basic model. For example, a server in Lucknow can communicate directly with one in Bengaluru. If the destination server is unavailable, the message remains queued at the sender's server.

---

### 3. SMTP: Message Transfer Between Mail Servers

SMTP is the principal application-layer protocol for Internet e-mail.

**Characteristics:**
- Defined in RFC 5321.
- Uses TCP for reliable data transfer.
- Uses TCP port 25 for server-to-server communication.
- Uses a command-response mechanism.
- Supports persistent TCP connections.
- Older than HTTP; its original RFC dates back to 1982.

![[Internet Email Architecture and Flow.png]]
### 3.1 Connection and Handshaking

1. **TCP connection:** The SMTP client connects to port 25 of the receiving server.
2. **Handshaking:** Client and server introduce themselves; sender and recipient addresses are identified.
3. **Message transfer:** The client transfers the message through TCP.
4. **Termination:** The client issues QUIT when it has no more messages to send.

TCP provides reliable data transfer.

### 3.2 SMTP Commands and Responses

Example: Rahul's mail server (`lucknow.in`) sends a message to Priya's mail server (`bengaluru.in`).

    S: 220 bengaluru.in
	    C: HELO lucknow.in
    S: 250 Hello lucknow.in
	    C: MAIL FROM: <rahul@example.in>
    S: 250 Sender ok
	    C: RCPT TO: <priya@example.in>
    S: 250 Recipient ok
	    C: DATA
    S: 354 Enter mail, end with "." on a line by itself
	    C: Hello Priya!
	    C: .
    S: 250 Message accepted for delivery
	    C: QUIT
    S: 221 Closing connection

| Command   | Purpose                  |
| --------- | ------------------------ |
| HELO      | Introduces the client    |
| MAIL FROM | Identifies the sender    |
| RCPT TO   | Identifies the recipient |
| DATA      | Begins message content   |
| QUIT      | Terminates the session   |

| Response | Meaning                       |
| -------- | ----------------------------- |
| 220      | Server ready                  |
| 250      | Action successful             |
| 354      | Ready to receive message data |
| 221      | Closing connection            |

**Message termination:** A single period (`.`) on a line by itself indicates the end of message data. The SMTP terminator is `CRLF.CRLF`, where CR means Carriage Return and LF means Line Feed.

### 3.3 Persistent Connections

SMTP allows multiple messages to be transferred over one TCP connection. For each message, the client begins a new transaction with MAIL FROM. QUIT is issued after all messages have been sent.

**Benefit:** Avoids repeatedly establishing TCP connections to the same receiving server.

### 3.4 Traditional SMTP Limitation: 7-bit ASCII

Traditional SMTP restricts message bodies to 7-bit ASCII. This was suitable when e-mail was primarily text-based and network capacity was limited.

Modern attachments contain binary data (images, audio and video). Therefore, binary data must be:
1. Encoded into ASCII-compatible data.
2. Transferred through SMTP.
3. Decoded back into binary at the destination.

Unlike traditional SMTP, HTTP does not require multimedia data to be ASCII-encoded before transfer.

**Practical experiment:** The textbook suggests connecting to an SMTP server using `telnet serverName 25` and manually issuing SMTP commands to observe the protocol.

---


### 4. E-mail Message Format

An e-mail message consists of two parts, defined by RFC 5322:

1. **Message Header:** Contains metadata such as sender, recipient and subject.
2. **Message Body:** Contains the actual message content.

The header and body are separated by a blank line (CRLF).

### Example
```Email-Sample
    From: rahul@example.in
    To: priya@example.in
    Subject: Meeting

    Hello Priya,
    Let us meet tomorrow.
```
### SMTP Commands vs. Message Headers

Although they contain similar information, SMTP commands and message headers serve different purposes:-

- **SMTP Commands (RFC 5321):** Instructions exchanged between mail servers to control message delivery.
- **Message Headers (RFC 5322):** Metadata included within the actual e-mail to describe its sender, recipient and subject.

| SMTP Commands | Message Headers |
|---|---|
| MAIL FROM | From: |
| RCPT TO | To: |
| Control message delivery | Describe the message |

**Remember:** SMTP commands belong to the protocol dialogue, whereas headers are part of the e-mail itself. The addresses may be identical, but the commands and headers serve different purposes.

---

### 5. Mail Access Protocols: Retrieving E-mails

After SMTP deposits a message in Priya's mailbox, how does she retrieve it?

### 5.1 Why SMTP Cannot Retrieve E-mails

SMTP is a **push protocol**: the sending mail server pushes messages to the receiving mail server.
Retrieval is a **pull operation**: the recipient's User Agent initiates communication to obtain stored messages.
Therefore, SMTP cannot be used for retrieving e-mails.

### 5.2 Why Always-on Shared Mail Servers?

Hosting a mail server on a user's laptop would require it to remain switched on and connected to the Internet continuously.
This is impractical. Instead, users maintain mailboxes on always-on shared mail servers and access them through local User Agents. Messages can therefore arrive even when personal devices are switched off.
The mail server authenticates users before granting mailbox access.

### 5.3 Two Common Retrieval Methods

**A. HTTP**
- Used by web-based e-mail and smartphone applications such as Gmail.
- The mail server provides an HTTP interface for users and an SMTP interface for communication with other mail servers.

**B. IMAP (Internet Mail Access Protocol)**
- Defined in RFC 3501 (as cited in the textbook).
- Commonly used with dedicated mail clients such as Microsoft Outlook.
- Allows users to access and manage messages stored on mail servers.

Both HTTP and IMAP support mailbox management, including creating folders, moving messages, deleting messages and marking messages as important.

---



## 2.4 Application Layer Protocol: DNS

### 1. Why Do We Need DNS?

Internet hosts have two identifiers :-

- **Hostname:** Human-friendly name, e.g. `www.iitk.ac.in`. Easy to remember, but variable-length and difficult for routers to process.
- **IP Address:** Fixed-format, hierarchical address used by network devices. An IPv4 address consists of four bytes, each ranging from 0–255 (e.g. `121.7.106.83`).

IP addresses are hierarchical: scanning from left to right provides increasingly specific information about the host's location within the Internet.

**Problem:** Humans prefer hostnames, while network devices use IP addresses.

**Solution:** DNS (Domain Name System) translates hostnames into IP addresses.

DNS is both:
1. A **distributed database** organised in a hierarchy of DNS servers.
2. An **application-layer protocol** that allows hosts to query this database.

DNS uses UDP port **53**. Applications such as HTTP and SMTP use DNS to resolve hostnames before contacting servers.

---

### 2. Services Provided by DNS

### 2.1 Hostname-to-IP Translation
Converts a hostname into its corresponding IP address so an application can contact the destination server.

Example: When Rahul in Lucknow visits `www.example.in`, his browser first obtains the server's IP address through DNS.

### 2.2 Host Aliasing
A complicated hostname can have simpler alias names.

- **Canonical hostname:** The actual hostname of the host.
- **Alias hostname:** A simpler, memorable alternative.

DNS uses a **CNAME** record to map an alias to its canonical hostname.

### 2.3 Mail Server Aliasing
E-mail addresses should be easy to remember, even when the actual mail-server hostname is complicated.

DNS uses **MX (Mail Exchange) records** to identify the canonical mail server for a domain.

An organisation can use the same alias for its web and mail servers, while DNS resolves them using different record types: CNAME for the web server and MX for the mail server.

### 2.4 Load Distribution
A hostname can be associated with multiple IP addresses belonging to replicated servers.

Example: A busy Indian website may operate replicated servers in Mumbai, Bengaluru and Hyderabad.

DNS returns the set of IP addresses but rotates their ordering between replies. Since clients typically contact the first listed address, this helps distribute traffic across servers.

DNS rotation is also used for multiple mail servers.

---

### 3. How DNS Resolution Works

![[D8fTqF-5Rwa4aJn_WmVjpVCpIPWwhuEanolfhnzAxajnQoyW8pVZFjWzy0155eNP003GiosyyC7BPd1Pfr60qYco9H43CKPTNJKdAhRrCux48fZMg6yw7uVWx8_rFoq_K0v-2ZA0487QJD7r3kJyHPtEONjbwPzkcklIfHTrtDUxFz0JtVGtxhIsy7qodfMp.jpeg]]
When an application needs an IP address:-

1. The browser extracts the hostname from the URL.
2. It passes the hostname to the DNS client running on the user's computer.
3. The DNS client sends a query to a DNS server.
4. The DNS client receives a reply containing the IP address.
5. The browser uses that IP address to establish a TCP connection with the destination server (port 80 in the textbook's HTTP example).

DNS introduces additional lookup delay, sometimes substantial. Caching helps reduce this delay.

### 3.1 Why Is DNS Distributed?

A single central DNS server would create four problems:

1. **Single Point of Failure:** If the server crashes, name resolution becomes unavailable.
2. **High Traffic:** One server would have to handle queries from Internet hosts worldwide.
3. **High Delay:** Distant clients would experience longer lookup times.
4. **Maintenance:** Maintaining and frequently updating a database containing every Internet host would be impractical.

**Solution:** DNS uses a distributed, hierarchical database. No single DNS server stores all Internet hostname-to-IP mappings.

### 3.2 DNS Server Hierarchy

![[DAifPUYqVPHSjFqhcgCbjOaz9LeITWBZPr8foxstCxzKR8AzeWJuXKxOiZoSgukyFviG9_eDVZ4p1TeXLuHniFNmDJEJSyj_kGuTrc4DeZQACSaJiabf12pKHTgWgYynXzG5nsbM4zEhA_PC0XAXcmLD4DPc2iYVaUASLN98W0K3TTfAnEpXMe9KueOZaxlC.jpeg]]
There are three main categories of hierarchical DNS servers:
1. **Root DNS Servers:** Provide IP addresses of the appropriate Top-Level Domain (TLD) servers.
2. **TLD DNS Servers:** Handle domains such as `.com`, `.org`, `.edu` and country-code domains such as `.in`. They provide information about authoritative DNS servers.
3. **Authoritative DNS Servers:** Store the official DNS records of an organisation's domain, including its web and mail servers.

**Local DNS Server:**

A local DNS server (also called a default name server) is typically provided by an ISP or institution.

- Usually located close to the user.
- Acts as a proxy, forwarding queries into the DNS hierarchy.
- Its IP address is commonly provided through DHCP.
- Users can configure alternative services such as Google's `8.8.8.8`.

A local DNS server is important but does not strictly belong to the root–TLD–authoritative hierarchy.

### 3.3 Recursive vs. Iterative Queries

![[FKMeeMVgQ6UBVDqLsUH1NlPeVx6kWLKaR8yWm-xCt3kvjj0Vgovdkz5jn5ylp7UVKD6dQxqB9fVRvudygavLMnWYOgHes-AeGTxEAQuTkD0h2jE40lfOw9wwT9RRNszAAOTmMbNRBsG4cgCTsgxxaib8G1eAGqaJs7VWJInA_uYeSp5Ua5NyFSEXC2DrXB2x.jpeg]]

<img src="https://lh3.googleusercontent.com/pw/ADCreHcDzbK4FY8RExEyQO82XsXu_OFQXOqMXfJx6q8TO_Tx4wYRJt9WaiktQr-4bF482giEXJmGfkLMszdS7Ufn_sjYphuuVOdpKVn7RI6laoHLFKiPUtFpU_kOUnZ_UJN7NjeJdt5Bp65KPlNKkiEpFrIF=w1708-h1044-s-no" width="780" height="520">

Consider Rahul's computer in Lucknow looking up `www.example.in`.

1. Rahul's computer asks its local DNS server to obtain the IP address. This is typically a **recursive query**.
2. The local DNS server queries a root server, which refers it to the `.in` TLD server.
3. The local DNS server queries the TLD server, which identifies the authoritative DNS server for `example.in`.
4. The local DNS server queries the authoritative server, which returns the requested IP address.
5. The local DNS server returns the result to Rahul's computer.

The queries from the local DNS server to the root, TLD and authoritative servers are typically **iterative queries**.

| Recursive Query | Iterative Query |
|---|---|
| Server is asked to obtain the answer on behalf of the client | Server returns a referral or the answer |
| Client expects the final result | Client follows referrals to other servers |
| Typically host → local DNS | Typically local DNS → root/TLD/authoritative |

**Textbook example:** An uncached lookup involves four queries and four replies, making a total of eight DNS messages. If an additional intermediate DNS server is involved, the total can increase to ten messages.

### 3.4 DNS Caching
![[uiBEfIEemlHpt9WHJ5mDp7dVcmZNXuUuwVi5guIbRHirI8xJRFxCnwCzWcO4Pd4w6uKlBlqDFj1eskORFam7uFb-yA5_Gzkn7gfW6As9R8KSWEhgHHtzPH9h3RxHxo28MKhPmkdG70CTr9-LKmitFt1oU93Js5d0p7Ddtb00a7lThX8qogB61robOWOJOpyz.jpeg]]
DNS servers cache resource records received in replies.

If the same hostname is queried again while its record remains cached, the DNS server can return the IP address without contacting other DNS servers.

Important points:
- A DNS server can answer from its cache even if it is not authoritative for that hostname.
- Cached records expire according to their TTL (Time to Live).
- The textbook mentions two days as a common example, not a universal fixed value.
- Local DNS servers can also cache TLD server addresses, allowing subsequent queries to bypass root servers.

**Benefits:** Reduced lookup delay and DNS traffic.

---

### 4. DNS Resource Records

DNS servers store information in **Resource Records (RRs)**.

Each resource record contains four fields:

`(Name, Value, Type, TTL)`

| RR Type | Purpose |
|---|---|
| A | Maps a hostname to its IPv4 address |
| NS | Identifies an authoritative DNS server for a domain |
| CNAME | Maps an alias hostname to its canonical hostname |
| MX | Identifies the canonical mail-server hostname |

**TTL (Time to Live):** Determines how long a resource record can remain in a DNS cache before it must be discarded.

**Important:** TTL is a field in every resource record, not a separate RR type.

### Understanding NS and A Together

Example:

    NS: example.in → dns.example.in
    A:  dns.example.in → 203.0.113.10

- NS identifies the authoritative DNS server.
- A provides the IP address of that DNS server.

When a DNS server is not authoritative for a hostname, it can use an NS record to identify the relevant authoritative server and an A record to obtain that server's IP address.

**MX vs. CNAME:**
- MX identifies the mail server for a domain.
- CNAME identifies the canonical hostname of an alias.

---

### 5. DNS Message Format

DNS has two message types:
1. Query
2. Reply

Both use the same format.

![[ExF8b2I0oQ8iICZ6x06fh1l6vhNeIB-ldjUoqxu_tabACzj40Ss_96WoGTApbg7jFM77BFtHsHdvSZA3AOAxeJhSRro0aUa9FX1aFHFGq-Q7FQV2793qVHhCdIyl9gfrbeLWQyLRIQNFky1j9ZgPC1l9ETgY5qOyXmAJGmqf-x8Ekc-9bC4NSb-H7L_BIytH.jpeg]]
### 5.1 Header (First 12 Bytes)

Contains:
- **16-bit Transaction ID:** Identifies the query; copied into the reply so the client can match the response.
- **QR Flag:** Identifies whether the message is a query (0) or reply (1).
- **AA Flag:** Indicates whether the responding server is authoritative.
- **RD Flag:** Indicates that recursion is desired.
- **RA Flag:** Indicates that the server supports recursion.
- **Four count fields:** Specify the number of entries in the Question, Answer, Authority and Additional sections.

### 5.2 Remaining Sections

1. **Question:** Contains the queried hostname and record type (A, MX, etc.).
2. **Answer:** Contains the resource records answering the query. Multiple records may be returned.
3. **Authority:** Contains information about relevant authoritative DNS servers.
4. **Additional:** Contains helpful records, such as the IP address of a mail server identified through an MX query.

---

### 6. Adding Records to the DNS Database

A **domain registrar** is a commercial entity that:
- Checks the uniqueness of a requested domain.
- Registers the domain name.
- Collects a registration fee.

When registering a domain, the organisation provides the names and IP addresses of its primary and secondary authoritative DNS servers.
The registrar ensures that appropriate NS and A records are entered into the relevant TLD DNS servers.

### Where Are the Records Stored?

**At the TLD DNS servers:**
- NS record identifying the organisation's authoritative DNS server.
- A record providing the IP address of that DNS server.

**At the organisation's authoritative DNS servers:**
- A record for its website (e.g. `www.example.in`).
- MX record for its mail server (e.g. `example.in`).

This distinction is important: TLD records establish delegation to the organisation's DNS servers, while authoritative records provide the actual mappings for the organisation's services.

DNS also supports dynamic updates, allowing records to be added or deleted through DNS messages (RFC 2136 and RFC 3007).

---

### 7. DNS Security

DNS is critical Internet infrastructure, making it an attractive target for attacks.

### 7.1 DDoS Attacks
Attackers flood DNS servers with traffic or queries to disrupt name resolution.

Examples from the textbook:

- **2002:** Attackers flooded root-server IP addresses with ICMP messages. The impact was limited partly because of packet filtering and DNS caching.
- **2016 Dyn Attack:** A Mirai botnet of approximately 100,000 infected IoT devices disrupted services including Amazon, Twitter, Netflix, GitHub and Spotify.

### 7.2 Man-in-the-Middle Attack
An attacker intercepts DNS queries and returns fraudulent replies.

### 7.3 DNS Cache Poisoning
An attacker injects false DNS records into a DNS server's cache, potentially redirecting users to malicious websites.

### 7.4 DNSSEC
DNS Security Extensions help protect DNS against forged and manipulated DNS data.

---

### 8. Practical Tool: nslookup

`nslookup` allows users to send DNS queries directly to DNS servers and inspect returned records.

Example:

    nslookup

It is available on Windows and UNIX-based systems.

It can be used to query root, TLD and authoritative DNS servers.

---

### 9. Quick Revision

| Concept                   | Key Point                                       |
| ------------------------- | ----------------------------------------------- |
| DNS purpose               | Hostname-to-IP translation                      |
| DNS architecture          | Distributed hierarchical database               |
| DNS protocol              | Application layer                               |
| DNS transport in textbook | UDP                                             |
| DNS port                  | 53                                              |
| Main DNS servers          | Root, TLD, Authoritative                        |
| Local DNS                 | Nearby resolver/proxy                           |
| Recursive query           | Server obtains answer on client's behalf        |
| Iterative query           | Server returns referral or answer               |
| Caching                   | Reduces lookup delay and DNS traffic            |
| TTL                       | Cache expiry time; RR field                     |
| A                         | Hostname → IPv4                                 |
| NS                        | Authoritative DNS server                        |
| CNAME                     | Alias → Canonical hostname                      |
| MX                        | Mail-server hostname                            |
| DNS messages              | Query and Reply                                 |
| Message sections          | Header, Question, Answer, Authority, Additional |
| DNS security              | DDoS, MITM, Cache Poisoning, DNSSEC             |

**Core Mental Model:**

DNS acts like the Internet's directory service:

- Hostname = Name you remember.
- IP address = Network address used to reach the host.
- DNS client = Requests the mapping.
- Local DNS = Coordinates the lookup.
- Root/TLD/Authoritative servers = Help locate the required mapping.
- DNS cache = Avoids repeating previous lookups.





---

## 2.5 Video Streaming and Content Distribution Networks (CDNs)

### 1. Video Streaming Fundamentals

Video streaming is one of the largest consumers of Internet bandwidth.

- More than 65% of global Internet traffic.
- Nearly 75% of mobile network traffic.

*Estimates cited by the textbook from Sandvine (2024) and Ericsson (2024).*

Major streaming platforms include Netflix, YouTube, Apple TV, Amazon Prime Video and TikTok.

#### 1.1 Digital Video and Compression

A video is a sequence of images (frames) displayed at a constant rate.

- Typical frame rates: 24 or 30 frames per second.
- An uncompressed digital image consists of an array of pixels.
- Each pixel is represented using bits encoding luminance (brightness) and colour information.

**Video compression** reduces the amount of data required to represent a video.

It involves a trade-off between:
- Video quality.
- Bit rate.
- Storage.
- Network bandwidth.

Higher bit rate → Generally higher video quality → More storage and bandwidth required.

Lower bit rate → Generally lower video quality → Less storage and bandwidth required.

#### 1.2 Bit Rate and Storage

Bit rate = Number of bits required to represent one second of video.

Typical compressed video bit rates:

| Quality | Approximate Bit Rate |
|---|---:|
| Low quality | 100 kbps |
| Ultra-high definition | 25 Mbps |

**Storage calculation**

Data Size (bits) = Bit Rate × Duration

Data Size (bytes) = Data Size (bits) ÷ 8

Example:

A 7 Mbps video lasting one hour:

7 × 10⁶ × 3,600 = 25,200 × 10⁶ bits

25,200 ÷ 8 = 3,150 MB ≈ 3 GB

#### 1.3 Throughput: The Critical Performance Metric

The most important performance measure for video streaming is **average end-to-end throughput**.

To sustain continuous playback:

Average Throughput ≥ Compressed Video Bit Rate

Example:

| Available Throughput | Video Bit Rate | Result |
|---|---:|---|
| 10 Mbps | 5 Mbps | Sufficient |
| 5 Mbps | 5 Mbps | Just sufficient on average |
| 3 Mbps | 5 Mbps | Insufficient |

If the network delivers data more slowly than the video consumes it, the client may eventually exhaust its buffer, causing playback interruptions.

**Bottleneck link:** End-to-end throughput is governed by the link with the lowest throughput along the network path.

T_end-to-end ≈ min(T₁, T₂, ..., Tₙ)

#### 1.4 Multiple Encodings

A streaming provider creates multiple versions of the same video at different bit rates.

Example:

| Version | Bit Rate | Quality |
|---|---:|---|
| Version 1 | 300 kbps | Low |
| Version 2 | 1 Mbps | Medium |
| Version 3 | 3 Mbps | High |

Users can receive different versions according to their available bandwidth.

**Why this matters:** Multiple encodings make adaptive video streaming possible, which leads to DASH.

---

### 2. HTTP Streaming and DASH

#### 2.1 Traditional HTTP Streaming

In HTTP streaming, a video is stored on an HTTP server as an ordinary file identified by a URL.

**Working:**

1. User selects a video.
2. Client establishes a TCP connection with the HTTP server.
3. Client sends an HTTP GET request for the video URL.
4. Server sends the video file in an HTTP response.
5. Client collects incoming bytes in an application buffer.
6. Once the buffer exceeds a predetermined threshold, playback begins.
7. The application retrieves, decompresses and displays video frames from the buffer.

**Client-side buffering**

The buffer temporarily stores incoming video data.

Its purpose is to:
- Absorb temporary variations in network throughput.
- Allow playback to continue while more data downloads.
- Reduce interruptions caused by short-term network slowdowns.

Downloading and playback happen simultaneously.

**Limitation of traditional HTTP streaming**

All clients receive the same video encoding in the approach described by the textbook, despite differences in available bandwidth.

For example:
- A user with fibre Internet might be capable of receiving high-quality video.
- A user with a slower mobile connection might struggle with the same encoding.

This results in either unnecessary quality limitations or playback interruptions.

This limitation motivated the development of DASH.

#### 2.2 Dynamic Adaptive Streaming over HTTP (DASH)

DASH allows the client to dynamically select video quality according to current network conditions.

**Core idea:** Store multiple encodings of the same video, divide them into short segments, and let the client choose which quality level to request.

**Working:**

1. Video provider creates multiple versions at different bit rates.
2. Each version is divided into short segments, typically a few seconds long.
3. Each version is stored on an HTTP server and identified by a URL.
4. Server maintains a manifest file containing the URLs and bit rates of available versions.
5. Client first requests the manifest.
6. Client measures received bandwidth and monitors its buffered video.
7. It selects an appropriate quality level for the next segment.
8. Client requests the segment using an HTTP GET request.
9. This process repeats throughout playback.

#### Manifest File

A manifest file tells the client:
- Which video versions are available.
- The bit rate of each version.
- The URLs associated with the versions.

It allows the client to discover the available representations and their resources.

#### Adaptive Bit Rate Selection

The client uses two important factors:

1. Measured received bandwidth.
2. Amount of video currently buffered.

| Network Condition | Client Behaviour |
|---|---|
| High bandwidth + Large buffer | Selects higher-bit-rate segments |
| Low bandwidth + Small buffer | Selects lower-bit-rate segments |
| Fluctuating bandwidth | Switches between quality levels |

This is particularly useful for mobile users whose bandwidth may fluctuate as they move between cellular coverage areas.

**Technical detail:** The textbook describes the client specifying a URL and byte range in HTTP GET requests for individual segments. While segments are downloading, the client measures throughput and runs a rate-determination algorithm to select the next segment's quality.

#### Traditional HTTP Streaming vs DASH

| Feature | Traditional HTTP Streaming | DASH |
|---|---|---|
| Encoding | One encoding | Multiple encodings |
| Bit rate | Fixed | Multiple available bit rates |
| Delivery | Video file | Individual segments |
| Adaptation | No dynamic adaptation in the described approach | Dynamic adaptation |
| Manifest | Not required in the described approach | Used |
| Quality selection | No per-segment selection | Client selects each segment's quality |

**Remember:** Traditional HTTP streaming delivers one encoding; DASH allows the client to switch between different encodings during playback.

---

### 3. Content Distribution Networks (CDNs)

#### 3.1 Why Are CDNs Necessary?

A straightforward approach to video distribution would be to build one massive data centre, store all videos there and stream directly to users worldwide.

However, this creates three problems.

**1. High latency and reduced throughput**

If a user is far from the data centre:
- Packets cross many communication links.
- Traffic may pass through multiple ISPs.
- Some links may be internationally located.
- The likelihood of encountering a bottleneck increases.

If one link provides throughput below the video's consumption rate, playback may freeze or buffer.

**2. Repeated transmission of popular content**

If thousands of users request the same video:
- The same data travels repeatedly over shared network links.
- Network bandwidth is wasted.
- The content provider may incur additional ISP transmission costs.

**3. Single Point of Failure (SPOF)**

If the central data centre or its Internet connectivity fails, it may become unable to distribute any video streams.

#### 3.2 What is a CDN?

A **Content Distribution Network (CDN)** manages servers in multiple geographically distributed locations.

It stores copies of content across these servers and directs user requests to suitable locations.

CDNs distribute:
- Videos.
- Images.
- Audio.
- Documents.
- Other web content.

**Primary objective:** Deliver content from a suitable CDN location to improve the user experience.

Instead of serving everyone from one central location, content is delivered through distributed servers.

#### Types of CDNs

**Private CDN:** Owned and operated by the content provider.

Examples:
- Google's CDN for YouTube.
- Netflix Open Connect.

**Third-party CDN:** Operated by a separate company that distributes content for multiple providers.

Examples:
- Akamai.
- Cloudflare.
- Amazon CloudFront.

#### 3.3 CDN Server Placement: Enter Deep vs Bring Home

After deciding to use a CDN, the provider must decide where to deploy its server clusters.

The textbook identifies two placement philosophies.

**A. Enter Deep**

Pioneered by Akamai.

Deploy server clusters deep inside the access networks of ISPs, often close to end users.

**Advantages:**
- Servers are very close to users.
- Fewer network links and routers may be traversed.
- Potentially lower delay and better throughput.

**Disadvantages:**
- Thousands of distributed locations.
- Higher maintenance overhead.
- More complex management.

**B. Bring Home**

Used by Limelight and many other CDN providers.

Build large server clusters at a smaller number of locations, often tens of sites, commonly at Internet Exchange Points (IXPs).

**Advantages:**
- Fewer server locations.
- Lower maintenance overhead.
- Easier management.

**Disadvantages:**
- Servers may be farther from end users.
- Potentially higher delay and lower throughput.

| Feature | Enter Deep | Bring Home |
|---|---|---|
| Deployment | Deep inside ISP access networks | Fewer major sites |
| Typical locations | ISP networks | IXPs |
| Number of sites | Thousands | Often tens |
| User proximity | Very close | Comparatively farther |
| Management | More complex | Comparatively simpler |
| Example | Akamai | Limelight |

**Enter Deep v/s Bring Home**

| Enter Deep                      | Bring Home                   |
| ------------------------------- | ---------------------------- |
| Deep inside ISP access networks | Fewer large deployment sites |
| Closer to users                 | Comparatively farther        |
| More complex maintenance        | Easier management            |
| Akamai                          | Limelight                    |
**Core distinction:** Enter Deep prioritises proximity to users; Bring Home prioritises simpler deployment and management.

#### 3.4 CDN Content Placement and Caching

Once CDN server locations are established, the CDN must decide which content should be stored at each location.

Storing every video at every location is inefficient because:
- Some videos are rarely requested.
- Some videos are popular only in particular countries.
- Storage capacity is limited.
- Content distribution incurs network costs.

The subset of content stored by servers at a particular location is collectively referred to as a **cache**.

CDNs use two fundamental content-placement strategies.

##### A. Push Caching

The CDN predicts which videos will be in greatest demand at each geographical location and proactively distributes them there.

**Working:**
1. Predict content demand.
2. Identify popular videos for each location.
3. Distribute selected videos from central servers to CDN locations.
4. Users retrieve videos from local caches.

Characteristics:
- Proactive content placement.
- Requires demand forecasting.
- Content is distributed before user requests.

Example: Netflix.

##### B. Pull Caching

Content is retrieved when a user requests it.

**Working:**
1. User requests a video.
2. Request is directed to a nearby cache.
3. Cache checks whether the video is available.
4. If available, it serves the video.
5. If unavailable, a cache miss occurs.
6. Cache retrieves the video from a central server or another CDN cluster.
7. Cache stores a local copy while simultaneously streaming the video.

Subsequent requests can retrieve the video from the local cache.

Example: YouTube.

**Cache Hit:** Requested content is already available in the local cache; it is served directly.

**Cache Miss:** Requested content is unavailable; it must be retrieved from another server.

**Streaming during a cache miss:** The cache does not have to wait for the entire video to download. Once it receives the beginning, it can start streaming while retrieving the remaining content.

**Cache Eviction:** When storage becomes full, the cache removes less frequently requested content to make room for fresher or more popular content.

| Feature | Push | Pull |
|---|---|---|
| Placement | Before user request | After user request |
| Method | Proactive | Reactive |
| Demand prediction | Required | Not necessarily required |
| Example | Netflix | YouTube |

Akamai combines both push and pull approaches.

#### 3.5 CDN Request Routing: DNS-Based Redirection

After deploying servers and placing content in caches, the CDN must determine which server should handle a user request.

Two tasks are involved:

1. Select a suitable CDN server cluster.
2. Redirect the user's request to that cluster.

Most CDNs use DNS to intercept and redirect requests.

##### Example: NetCinema and KingCDN

Suppose:
- NetCinema is the content provider.
- KingCDN is its third-party CDN.
- A user requests `http://video.netcinema.com/6Y7B23V`.

The hostname identifies the video-serving service, while the final identifier specifies the video.

**DNS redirection: Six steps**

1. User visits NetCinema's website.
2. User clicks the video URL. The host sends a DNS query for `video.netcinema.com`.
3. The Local DNS Server (LDNS) forwards the query to NetCinema's authoritative DNS server. Instead of returning an IP address, NetCinema returns a KingCDN hostname: `a1105.kingcdn.com`.
4. The LDNS sends another DNS query, this time for `a1105.kingcdn.com`. KingCDN's DNS infrastructure returns the IP address of a suitable CDN server.
5. The LDNS forwards the selected CDN server's IP address to the user's host.
6. The client establishes a TCP connection directly with that server and sends an HTTP GET request for the video.

If DASH is used, the server also provides a manifest file, and the client dynamically requests segments from different quality versions.

**Important distinction:**
- DNS resolution helps select the CDN server.
- HTTP requests and delivers the video.
- DNS does not transfer the video itself.

##### CDN Cluster Selection

A CDN needs to choose an appropriate server cluster for each client. The textbook describes two approaches.

**A. Geographical Proximity**

The CDN maps the client's LDNS IP address to a geographical location using commercial geolocation databases, such as Quova and MaxMind.

It then selects the geographically closest cluster.

**Limitations:**
- Geographic proximity does not necessarily mean network proximity.
- A geographically close cluster may have a longer network path.
- Different paths have different numbers of hops.
- Users may use remotely located LDNS servers, making the LDNS location different from the actual user's location.
- This method does not account for changing network delay and available bandwidth.

**B. Real-Time Performance Measurement**

CDNs periodically measure network performance between their clusters and LDNS servers.

Measurements include:
- Delay.
- Packet loss.

Possible probing techniques:
- Ping messages.
- DNS queries.

The CDN uses these measurements to identify clusters performing well under current network conditions.

**Limitation:** Some LDNS servers do not respond to such probes.

| Feature | Geographical Selection | Real-Time Measurement |
|---|---|---|
| Basis | Physical distance | Network performance |
| Information | LDNS geolocation | Delay and packet loss |
| Adaptation | Limited | Periodic measurements |
| Limitation | Geographic distance may misrepresent network proximity | Some LDNSs do not respond |

**Important:** The geographically closest server is not necessarily the best-performing server.

---

### 4. Industry Case Studies

The following companies demonstrate how the preceding CDN principles work in practice.

#### 4.1 Akamai: Living on the Edge

Akamai is a pioneer of CDN technology, distributing Internet content since the late 1990s. It has also expanded into edge-based computing.

**Scale cited by the textbook (late 2023):**
- More than 360,000 servers.
- Approximately 4,200 edge locations.
- More than 1,350 networks.
- More than 175 Tbps of data delivery.

*Historical figures, not necessarily current operational statistics.*

**Two core components:**

1. Content replication and placement algorithms:
   - Determine how many copies of content should exist.
   - Respond to sudden increases in demand (flash crowds).
   - Place content close to requesting users.

2. Redirection service:
   - Direct users to nearby available servers.
   - Similar to the DNS-based redirection mechanism discussed earlier.

**Akamai's approach:**
- Strong emphasis on Enter Deep.
- Server clusters deployed within ISP access networks.
- Combines push and pull content distribution.

**Takeaway:** Akamai demonstrates distributed placement, intelligent replication and request redirection at Internet scale.

#### 4.2 Google: Data Centres and Network Infrastructure

Google operates an extensive global infrastructure supporting Search, Gmail, YouTube, Maps, Docs and other services.

Its infrastructure consists of two major tiers.

**A. Large-Scale Data Centres**

Serve dynamic and often personalised content.

Examples:
- Search results.
- Gmail messages.
- Personalised application content.

The textbook cites approximately 23 mega data centres across North and South America, Europe and Asia, each potentially containing around 100,000 servers.

**B. Network Edge Sites**

Google operates:
- Google Global Cache (GGC) sites.
- Network edge sites.

These allow ISPs to serve relatively static Google content from within their own networks.

Examples:
- YouTube videos.
- Google Play content.

Benefits:
- Reduced distance to users.
- Improved user experience.
- Reduced need to carry certain Google traffic from outside the ISP network.

**C. Private Network: B4**

Google operates a private global Wide Area Network (WAN), called B4, connecting its geographically distributed data centres.

Its Edge Points of Presence (POPs) connect to ISP and private networks through:
- Internet Exchange Points.
- Interconnection facilities.

**D. Google Cloud**

Google also provides cloud infrastructure to third-party companies.

Example: Spotify uses Google Cloud to run its services.

The textbook cites Google Cloud data centres in 40 regions in Fall 2024.

**How the infrastructure works**

Google Search:
1. A user sends a search query.
2. Nearby edge infrastructure may serve static content.
3. The query is forwarded over Google's private network to a mega data centre.
4. Personalised search results are retrieved.

YouTube:
- Video may come from a bring-home cache.
- Surrounding webpage content may come from a nearby enter-deep cache.
- Advertisements may come from data centres.

**Takeaway:** Google combines large data centres, edge sites, a private WAN and ISP/IXP interconnections to deliver different types of content efficiently.

#### 4.3 Netflix: Open Connect

Netflix's video distribution architecture has two major components:

1. Amazon Cloud.
2. Its private CDN, Netflix Open Connect.

**A. Amazon Cloud Responsibilities**

The cloud handles:

- Website and backend services: registration, login, billing, catalogue, browsing, search and recommendations.
- Content ingestion: receiving studio master versions and uploading them to cloud hosts.
- Content processing: creating multiple formats and bit-rate versions for desktops, smartphones and televisions.
- CDN uploads: transferring processed versions to Open Connect.

**B. Netflix Open Connect**

When Netflix launched streaming in 2007, it initially used three third-party CDN companies.

It later created its own private CDN, Open Connect.

Server racks are installed:
- At Internet Exchange Points.
- Inside residential ISP networks.

Figures cited by the textbook:
- More than 200 IXP locations.
- Hundreds of ISP locations.

Server characteristics:
- Several 10 Gbps Ethernet ports per server.
- More than 100 TB storage per server.
- Some IXP installations contain tens of servers and can store the entire library with multiple versions.

**C. Push Caching**

Netflix uses push caching to populate its CDN servers.

1. Predict which videos will be popular.
2. Identify what should be stored at each location.
3. Push content during off-peak hours.
4. Locations with enough storage may receive the entire library.
5. Locations with limited storage receive only popular videos.
6. Popularity is determined daily.

**D. Video Delivery Workflow**

When a user selects a movie:

1. Netflix software in Amazon Cloud identifies CDN servers containing the movie.
2. It selects a suitable server.
3. If the residential ISP has a Netflix rack containing the movie, that rack is typically selected.
4. Otherwise, a nearby IXP server is typically selected.
5. Netflix provides the client with the selected server's IP address and a manifest file.
6. Client directly communicates with that CDN server.
7. Client requests video chunks using HTTP GET requests with byte-range headers.
8. Client measures throughput and selects the quality of the next chunk.

**E. Adaptive Streaming**

- Uses a proprietary version of DASH.
- Chunks are approximately four seconds long.
- The client dynamically selects quality based on received throughput.

**F. Why Netflix Does Not Require DNS Redirection**

Netflix software running in Amazon Cloud directly informs the client which CDN server to use.

Therefore, the described architecture does not require DNS-based CDN redirection for server selection.

**Takeaway:** Netflix separates cloud-based application and video-processing functions from video delivery through its private CDN.

#### 4.4 YouTube: Google's Private CDN

YouTube began in April 2005 and was acquired by Google in November 2006.

The textbook describes it as a massive video-sharing platform handling billions of video views daily.

**A. CDN Infrastructure**

YouTube uses Google's private CDN, with server clusters at hundreds of:
- IXP locations.
- ISP locations.

It also distributes videos directly from large Google data centres.

**B. Pull Caching**

Unlike Netflix, YouTube uses pull caching.

1. User requests a video.
2. DNS redirection directs the user to an appropriate CDN cluster.
3. Cluster checks its local cache.
4. If the video exists, it is served directly.
5. If absent, it is retrieved from another server.
6. A local copy is stored while the video is streamed.

**C. DNS Redirection and Cluster Selection**

YouTube generally directs users to the cluster with the lowest Round-Trip Time (RTT).

RTT = Time taken for a packet to travel to a destination and for a response to return.

Sometimes YouTube selects a more distant cluster to balance the load across its clusters.

**D. Video Upload and Processing**

1. Users upload videos over HTTP.
2. YouTube processes the uploaded videos.
3. Videos are converted into YouTube-compatible formats.
4. Multiple bit-rate versions are created.
5. Processing takes place in Google's data centres.
6. The resulting versions are distributed through Google's CDN.

**Takeaway:** YouTube combines DNS-based redirection, pull caching and RTT-based cluster selection, with load balancing sometimes taking priority over selecting the nearest cluster.

*The textbook excerpt describes Netflix's proprietary DASH implementation but does not explicitly establish that YouTube uses DASH.*

**Netflix vs YouTube**

| Feature                   | Netflix                                | YouTube                      |
| ------------------------- | -------------------------------------- | ---------------------------- |
| CDN                       | Open Connect                           | Google's private CDN         |
| Cloud                     | Amazon Cloud                           | Google infrastructure        |
| Caching                   | Push                                   | Pull                         |
| DNS-based CDN redirection | Not required in described architecture | Used                         |
| Server selection          | Netflix software in Amazon Cloud       | DNS-based cluster selection  |
| Video processing          | Amazon Cloud                           | Google data centres          |
| Chunk duration            | Approximately 4 seconds                | Not specified in the excerpt |
| Cluster selection         | Movie availability and suitable server | RTT and load balancing       |

---




---
## 2.6 Socket Programming: Creating Network Applications

### 1. Network Application Fundamentals

A network application typically consists of two programs running on different end systems:

- Client program
- Server program

When executed, they create processes that communicate by reading from and writing to **sockets**.

**Socket:** Interface between an application process and the transport layer.

#### 1.1 Types of Network Applications

| Open Application | Proprietary Application |
|---|---|
| Protocol publicly specified (e.g. RFC) | Protocol not publicly specified |
| Independent implementations can interoperate | Usually requires compatible client and server implementations |
| Example: Chrome and Apache Web Server | Custom client-server application |

**Port selection:**
- Standardised applications use their associated well-known port numbers.
- Proprietary applications should avoid well-known ports.

#### 1.2 Choosing a Transport Protocol

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable byte stream | Independent datagrams |
| Ordered delivery | No delivery or ordering guarantee |
| Connection establishment required | No connection establishment |

The developer chooses the transport protocol according to application requirements.

#### 1.3 Socket Addressing

A socket is associated with an IP address and port number.

- IP address identifies the host.
- Port number identifies the receiving application socket.

**UDP destination address:**
`Destination IP + Destination Port`

The source address (`Source IP + Source Port`) is attached automatically by the operating system.

---

### 2. UDP Socket Programming

UDP sends independent datagrams. Each outgoing message must specify its destination address.

#### 2.1 Application Workflow

Example: Client sends a sentence; server converts it to uppercase and returns it.

1. Server creates a UDP socket and binds to port `12000`.
2. Client creates a UDP socket.
3. Client sends a message using `sendto()`.
4. Server receives the message using `recvfrom()`.
5. Server processes the message.
6. Server replies using `sendto()` and the client's address.
7. Client receives the response.

#### 2.2 UDP Client

```python
from socket import *

serverName = 'hostname'
serverPort = 12000

clientSocket = socket(AF_INET, SOCK_DGRAM)

message = input('Input lowercase sentence:')

clientSocket.sendto(
    message.encode(), (serverName, serverPort)
)

modifiedMessage, serverAddress = clientSocket.recvfrom(2048)

print(modifiedMessage.decode())

clientSocket.close()
```

#### 2.3 UDP Server

```python
from socket import *

serverPort = 12000
serverSocket = socket(AF_INET, SOCK_DGRAM)

serverSocket.bind(('', serverPort))

while True:
    message, clientAddress = serverSocket.recvfrom(2048)

    modifiedMessage = message.decode().upper()

    serverSocket.sendto(
        modifiedMessage.encode(), clientAddress
    )
```

#### 2.4 Essential UDP Functions

| Function | Purpose |
|---|---|
| `socket(AF_INET, SOCK_DGRAM)` | Creates IPv4 UDP socket |
| `bind()` | Assigns local port to server socket |
| `sendto()` | Sends datagram with destination address |
| `recvfrom()` | Receives datagram and sender address |
| `close()` | Closes socket |

**Important:**
- The server explicitly binds to port `12000`.
- The client's port is assigned automatically by the OS.
- `sendto()` requires a destination address.
- `recvfrom()` returns both message and sender address.
- `encode()`: String → Bytes.
- `decode()`: Bytes → String.
- The server remains active in its infinite receive loop.

---

### 3. TCP Socket Programming

Unlike UDP, TCP is connection-oriented. Communication begins only after establishing a TCP connection.

#### 3.1 TCP Connection Establishment

1. Server creates a welcoming socket.
2. Server binds it to a port and listens for connections.
3. Client creates a TCP socket and calls `connect()`.
4. TCP performs the three-way handshake.
5. Server accepts the connection using `accept()`.
6. A dedicated connection socket is created.
7. Both processes exchange data through their sockets.

The three-way handshake occurs at the transport layer and is invisible to the application programs.

#### 3.2 Welcoming Socket vs Connection Socket

A TCP server uses two types of sockets:

| Welcoming Socket (`serverSocket`) | Connection Socket (`connectionSocket`) |
|---|---|
| Initial point of contact | Dedicated to a particular client |
| Listens for connection requests | Exchanges application data |
| Remains open for new clients | Closed when that client connection ends |
| Created using `socket()` | Created by `accept()` |

A server can maintain multiple client-specific connections using the same listening port.

#### 3.3 TCP Client

```python
from socket import *

serverName = 'servername'
serverPort = 12000

clientSocket = socket(AF_INET, SOCK_STREAM)

clientSocket.connect((serverName, serverPort))

sentence = input('Input lowercase sentence:')

clientSocket.send(sentence.encode())

modifiedSentence = clientSocket.recv(1024)

print(modifiedSentence.decode())

clientSocket.close()
```

#### 3.4 TCP Server

```python
from socket import *

serverPort = 12000
serverSocket = socket(AF_INET, SOCK_STREAM)

serverSocket.bind(('', serverPort))
serverSocket.listen(1)

while True:
    connectionSocket, addr = serverSocket.accept()

    sentence = connectionSocket.recv(1024).decode()
    capitalizedSentence = sentence.upper()

    connectionSocket.send(capitalizedSentence.encode())

    connectionSocket.close()
```

#### 3.5 Essential TCP Functions

| Function | Purpose |
|---|---|
| `socket(AF_INET, SOCK_STREAM)` | Creates IPv4 TCP socket |
| `bind()` | Assigns local port |
| `listen()` | Enables listening for connection requests |
| `connect()` | Initiates TCP connection |
| `accept()` | Accepts client and creates connection socket |
| `send()` | Sends bytes through established connection |
| `recv()` | Receives bytes from connection |
| `close()` | Closes socket |

**Important:**
- `listen(1)` specifies the requested backlog of pending connections, not the maximum number of active clients.
- `accept()` creates a new client-specific connection socket.
- Closing `connectionSocket` does not close `serverSocket`.
- The textbook's example processes clients sequentially.

#### 3.6 UDP vs TCP Socket Programming

| Feature | UDP | TCP |
|---|---|---|
| Socket type | `SOCK_DGRAM` | `SOCK_STREAM` |
| Connection | Not established | Three-way handshake |
| Client sends | `sendto()` | `send()` |
| Client receives | `recvfrom()` | `recv()` |
| Server receives | `recvfrom()` | `accept()` then `recv()` |
| Server sends | `sendto()` | `send()` |
| Server sockets | One socket in example | Welcoming + connection socket |
| Addressing | Destination specified per datagram | Established through connection |
| Service | Unreliable datagrams | Reliable, ordered byte stream |

**Crucial distinction:**

- UDP preserves individual datagrams.
- TCP provides a continuous byte stream, not application message boundaries.

TCP does not guarantee that one `send()` corresponds to one `recv()`. Applications must define their own message framing.

---

### 4. Socket Programming with QUIC

### 4.1 QUIC Overview

QUIC is a connection-oriented transport protocol built over UDP.

It is used by HTTP/3.

Unlike traditional TCP-based HTTP/2 communication, HTTP/3 establishes a QUIC connection over UDP.

### 4.2 Connection Establishment

QUIC integrates the TLS 1.3 handshake into its own handshake.

This allows connection establishment and encryption setup to occur in parallel rather than sequentially.

Despite UDP being connectionless, QUIC maintains connection information across multiple HTTP requests.

### 4.3 QUIC Streams and Multiplexing

A QUIC connection can contain multiple independent streams.

Each stream has its own stream ID.

Example:

| Stream | Resource |
|---|---|
| Stream 1 | HTML |
| Stream 2 | CSS |
| Stream 3 | Image |

HTTP/3 specifies:
- QUIC connection ID.
- Stream ID.

QUIC handles:
- Encryption.
- Breaking data into smaller frames.
- Stream multiplexing.
- Stream prioritisation.

**Stream independence:**
- Each stream delivers bytes in order within that stream.
- Different streams do not require a common ordering.
- Multiple streams can progress concurrently.

For example, HTML can be prioritised over images and JavaScript.

### 4.4 HTTP/3 and QUIC API

**Important:** HTTP/3 application code interacts with the QUIC API, not directly with the underlying UDP socket API.

Although QUIC runs over UDP, the application developer interacts with QUIC as the transport protocol.

### TCP vs QUIC

| Feature | TCP | QUIC |
|---|---|---|
| Underlying transport | TCP | UDP |
| Connection-oriented | Yes | Yes |
| Handshake | TCP handshake | QUIC handshake |
| Encryption integration | Separate TLS handshake in the HTTP/2 comparison | Integrated TLS 1.3 handshake |
| Data organisation | Ordered byte stream | Multiple streams |
| Multiplexing | Not provided by TCP itself | Supported |
| Application interface | TCP socket API | QUIC API |
| Used by | HTTP/1.1 and HTTP/2 | HTTP/3 |

---

### 5. Revision

### Essential Concepts

1. Socket = Interface between application and transport layer.
2. `AF_INET` = IPv4 address family.
3. `SOCK_DGRAM` = UDP socket.
4. `SOCK_STREAM` = TCP socket.
5. UDP requires destination addressing for each outgoing datagram.
6. TCP establishes a connection before exchanging data.
7. TCP server uses a welcoming socket and client-specific connection sockets.
8. TCP provides reliable, ordered byte-stream delivery.
9. TCP does not preserve application message boundaries.
10. QUIC runs over UDP but provides connection-oriented communication.
11. QUIC integrates TLS 1.3 handshake functionality.
12. QUIC supports multiple independent streams.
13. HTTP/3 interacts with the QUIC API rather than the UDP socket API.

### Active Recall

- [ ] What is a socket?
- [ ] Differentiate open and proprietary applications.
- [ ] What is the role of an IP address and port number?
- [ ] Why does UDP use `sendto()` and `recvfrom()`?
- [ ] Why does a UDP server bind to a port?
- [ ] What happens during the TCP three-way handshake?
- [ ] Differentiate a welcoming socket and connection socket.
- [ ] Why does TCP not require destination addressing for every message?
- [ ] Why doesn't one TCP `send()` necessarily correspond to one `recv()`?
- [ ] What is the purpose of `listen()` and `accept()`?
- [ ] Why does closing a connection socket not terminate the server?
- [ ] How does QUIC establish a connection over UDP?
- [ ] What are QUIC streams and stream IDs?
- [ ] Why does HTTP/3 communicate through the QUIC API?
