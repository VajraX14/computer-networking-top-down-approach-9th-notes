# Chapter 1: Computer Networks and the Internet

```

CHAPTER 1: COMPUTER NETWORKS AND THE INTERNET

1. THE INTERNET OVERVIEW
   │
   ├── 1.1 What Is the Internet?
   │   │
   │   ├── Nuts-and-Bolts Description
   │   │   ├── End Systems (Hosts)
   │   │   ├── Communication Links
   │   │   ├── Packet Switches
   │   │   └── ISPs
   │   │
   │   ├── Services Description
   │   │   ├── Distributed Applications
   │   │   ├── Network Services
   │   │   └── Application Requirements
   │   │
   │   └── Socket Interface
   │       ├── Application Programming Interface (API)
   │       ├── Application-to-Transport Interface
   │       └── Access to TCP / UDP Services
   │
   └── 1.2 What Is a Protocol?
       ├── Protocol Definition
       ├── Message Format
       ├── Message Order
       └── Actions on Message Transmission / Reception

2. THE NETWORK EDGE
	├── 2.1 Participants
	│   ├── End Systems / Hosts
	│   ├── Clients vs. Servers
	│   └── Data Centers
	│
	├── 2.2 Access Networks
	│   ├── Wired Access
	│   │   ├── DSL
	│   │   ├── Cable / HFC
	│   │   ├── FTTH
	│   │   └── Ethernet
	│   │
	│   └── Wireless Access
	│       ├── Wi-Fi
	│       ├── 4G / 5G Cellular
	│       ├── 5G Fixed Wireless
	│       └── Satellite Internet
	│
	└── 2.3 Physical Media
	    ├── Guided Media
	    │   ├── Twisted-Pair Copper
	    │   ├── Coaxial Cable
	    │   └── Fiber Optics
	    │
	    └── Unguided Media
	        ├── Terrestrial Radio
	        └── Satellite Radio

3. THE NETWORK CORE (Infrastructure)
   ├── Packet Switching
   │   ├── Store-and-Forward Transmission (L / R)
   │   ├── Output Buffers & Queuing
   │   └── Statistical Multiplexing (Dynamic On-Demand Sharing)
   ├── Circuit Switching
   │   ├── Reserved Capacity (FDM vs. TDM)
   │   └── Packet vs. Circuit Trade-offs
   ├── Router Mechanics
   │   └── Forwarding (Local Table Lookup) vs. Routing (Global Path Calculation)
   └── Network of Networks (Access ISPs, Regional ISPs, Tier-1 ISPs, IXPs, Content Provider Networks)

4. PERFORMANCE METRICS
   ├── Nodal Delay: d_nodal = d_proc + d_queue + d_trans + d_prop
   │   ├── Transmission Delay (d_trans = L / R) [Bandwidth-bound]
   │   └── Propagation Delay (d_prop = d / s) [Distance-bound]
   ├── Traffic Intensity (I = L·a / R) & Buffer Overflow / Packet Loss
   ├── Throughput & The Bottleneck Link
   └── Diagnostic Tools (Traceroute)

5. PROTOCOL LAYERING & ARCHITECTURE
   ├── The 5-Layer Internet Stack (Application, Transport, Network, Link, Physical)
   ├── OSI 7-Layer Comparison (Presentation & Session Layers)
   ├── Protocol Data Units (Message → Segment → Datagram → Frame → Bits)
   ├── Encapsulation & Decapsulation (Headers + Payload)
   └── Architectural Principles (End-to-End Argument & IP Hourglass)

6. BROADER CONTEXT
   ├── Networks Under Attack (Malware, Botnets, DoS/DDoS, Packet Sniffing, IP Spoofing)
   └── Historical Evolution (ARPAnet 1969 → TCP/IP → NSFNET → WWW 1990s → Cloud/5G Today)

```



# 1. What Is the Internet?
The Internet can be described from two distinct, complementary angles: as a collection of physical hardware and software components, or as a service infrastructure for applications.
## 1.1 Nuts-and-Bolts Description (Infrastructure View of the Internet)

**1.  Key Hardware Components**
- **End Systems (Hosts):**
    - The term "**hosts**" or "**end systems**" refers to all connected computing devices. 
    - They act as the source or destination of network communication.
	    - Traditional: Desktop PCs, Linux workstations and servers.
		- Modern: Smartphones, tablets and Internet of Things (IoT) devices.
    - Each End systems are interconnected by a network of communication links and packet switches.

	**Clients vs. Servers:** End systems are informally divided into 
	- **Clients:** Desktops, laptops and smartphones that request services.
	- **Servers:** Computers that provide services, store data and distribute content.
	- Servers are often housed in large data centres.

- **Communication Links:** Physical media connecting end systems and packet switches.
	- Carry data in the form of electromagnetic signals.
	- Different links operate at different **transmission rates**, measured in bits per second (bps).
    1. Guided Media (Physical cables)
	   - Twisted-pair copper wire.
	   - Coaxial cable.
	   - Optical fibre.
	2. Unguided Media (Wireless transmission)
	   - Radio waves.
	   - Wi-Fi.
	   - Cellular communication.
	   - Satellite communication.

- **Packets:** When an end system has data to send, it segments the message into smaller chunks of data and appends header bytes. The resulting packages of information are called **packets**.
- **Packet Switches:** Intermediate devices that take an arriving packet on an incoming link and forward it onto an outgoing link toward its destination.
    - **Link-Layer Switches:** Typically deployed in access networks.
    - **Routers:** Typically deployed in the network core.
    - **Route (Path):** The exact sequence of communication links and packet switches traversed by a packet from sender to receiver.

- **Internet Service Providers (ISPs)**
	- End systems access the Internet through ISPs.
	- Examples include residential, corporate, university, Wi-Fi and cellular ISPs.
	- ISPs interconnect with one another to form a global network.
	- Interconnection involves regional and global providers, Internet Exchange Points (IXPs) and content provider networks built from high-speed routers and fiber-optic backbones.

> [!abstract] The Transportation Analogy
> Packet-switched networks can be understood through the analogy of a transportation network.
> 
> | Networking Component | Transportation Analogy                   |
| -------------------- | ---------------------------------------- |
| Packets              | Trucks carrying segmented cargo          |
| Communication Links  | Roads and highways                       |
| Packet Switches      | Road intersections directing traffic     |
| End Systems          | Origin factory and destination warehouse |
| Routes               | Sequence of roads and intersections      |
| ISPs                 | Interconnected transportation operators  |
| Protocols            | Traffic rules and regulations            |

---
## 1.2 Services Description (Service-Based View of the Internet)

### 1. The Internet as a Service Provider
- The Internet can be viewed as a global communication infrastructure that provides services to applications.
- Examples of Internet applications include messaging, email, mapping, video streaming and social media.
- The Internet enables these applications to exchange data across geographically distributed devices.

### 2. Distributed Applications
- **Distributed Applications:** Software applications that run on multiple separate end systems and communicate by exchanging data over a network.
- These applications run at the network edge (end systems), not inside packet switches.
- To develop an Internet application, programmers write software that runs on the communicating end systems (e.g., client and server).

### 3. Socket Interface (Socket API)
- A **Socket Interface** is an Application Programming Interface (API) through which an application process accesses transport-layer communication services.
- It acts as the programming interface between an application process and the operating system's networking stack.
- It allows an application running on one end system to send data to and receive data from an application running on another end system.
- The socket API provides operations such as establishing connections, sending data and receiving data.

### 4. Transport Service Selection
Applications choose a transport protocol according to their requirements:

- **TCP:** Reliable, connection-oriented communication.
- **UDP:** Connectionless, best-effort communication.

**Key Takeaway:**
The Internet provides communication services to distributed applications. The socket API allows application programs to access these services, while TCP and UDP offer different transport capabilities.

---

## 1.3 Protocols, Standards, and Governance

### 1.3.1 **What Is a Protocol?**
A **protocol** defines the rules governing communication between two entities.

1. **Message Format (Syntax & Semantics):** What specific fields are included, how they are structured, and what they mean.
2. **Message Order (Sequence):** The precise sequence in which messages must be transmitted and received.
3. **Actions Taken:** Operations triggered upon transmitting a message, receiving a message, or encountering an event (e.g., timer expiration or no response).- 
#### 1.3.1.1 Human Protocol — Asking for Time

~~~mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob

    A->>B: Hi
    B-->>A: Hi
    A->>B: What time is it?
    B-->>A: 2:00 PM
~~~

**What makes this a protocol?**
- Both participants understand the meaning of the messages.
- Messages follow an expected sequence.
- Each response depends on the message received.
- An unexpected response or absence of a response can interrupt communication.

#### 1.3.1.2 Computer Protocol — Retrieving a Web Page

~~~mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Web Server

    Note over C,S: Transport Layer — TCP Three-Way Handshake
    C->>S: SYN (Connection Request)
    S-->>C: SYN-ACK (Acknowledgement)
    C->>S: ACK (Connection Established)

    Note over C,S: Application Layer — HTTP Request/Response
    C->>S: HTTP GET (Request Resource)
    S-->>C: HTTP Response (Status + Headers + Content)
~~~

**What happens here?**

1. **Connection Establishment:** TCP establishes a connection through a three-way handshake.
2. **Request:** The browser sends an HTTP GET request for a resource.
3. **Response:** The server returns an HTTP response containing a status, headers and requested content.

#### 1.3.1.3 An Important Distinction: Multiple Protocols Cooperate
Web page retrieval involves multiple protocols, each performing a specific function:

- **HTTP (Application Layer):** Defines how browsers request web resources and how web servers respond.
- **TCP (Transport Layer):** Establishes a connection and provides reliable, ordered data delivery.
- **IP (Network Layer):** Provides logical addressing and best-effort datagram delivery across networks.

**Key Idea:** These protocols work together, with each handling a different responsibility.

#### TCP/IP Protocol Suite

- **TCP/IP:** The name of the entire Internet protocol suite, derived from its foundational protocols TCP and IP.
- **IP:** Defines IP datagram formats and addressing, enabling routers and end systems to forward and receive datagrams.
- **TCP:** Provides reliable, connection-oriented transport services.
- **UDP:** An alternative, connectionless transport protocol that provides best-effort delivery.

**Remember:** TCP and UDP belong to the Transport Layer, while IP belongs to the Network Layer. All are part of the TCP/IP protocol suite.
### 1.3.2 Standards and Governance
**Internet Standards:** Developed by the **IETF** (Internet Engineering Task Force).
- **RFCs (Requests for Comments):** Highly technical documents defining core Internet protocols such as TCP, IP, HTTP, and SMTP.
- **IEEE 802 Committee:** 
	- Develops standards for Local Area Networks (LANs) and related technologies.
	- Important examples:
	  - IEEE 802.3: Ethernet.
	  - IEEE 802.11: Wi-Fi.
---

# 2. Network Edge (Participants)

The **network edge** consists of end systems that run network applications and communicate with other end systems over the Internet.

## 2.1 Participants at the Network Edge

- **End systems (hosts):** Devices such as computers, smartphones and servers that run network applications.
- Hosts perform two major roles:
  - **Clients:** Request services or resources.
  - **Servers:** Provide services or resources to clients.
- Servers are commonly housed in large **data centers**, which contain interconnected servers operated by companies such as Google.

## 2.2 Access Networks

> An access network connects an end system to the first router (edge router) on its path to a distant end system.

Access networks provide the connection between end users and the Internet Service Provider (ISP).

### 2.2.1 Local Network Access: Ethernet and WiFi

Devices connect to a Local Area Network (LAN) before accessing the Internet.

**A. Ethernet (Wired LAN)**

- A widely used wired LAN technology.
- Connects devices to network switches, typically using twisted-pair copper cables.
- Optical fiber is also supported.
- Supports transmission rates ranging from 100 Mbps to multiple Gbps, depending on the Ethernet standard.

**B. WiFi (Wireless LAN)**

- Based on the IEEE 802.11 family of standards.
- Connects devices wirelessly to an **Access Point (AP)**.
- The access point typically connects to the wired network through Ethernet.
- Uses a shared radio medium, meaning available wireless capacity is shared among connected devices.

- Home networks commonly combine Ethernet and WiFi through a home router/gateway.

### 2.2.2 Residential Broadband Access

Residential broadband technologies connect a home network to the ISP.

The four major technologies are DSL, Cable, FTTH and 5G Fixed Wireless.

#### A. DSL (Digital Subscriber Line)

- Uses existing telephone infrastructure to provide broadband Internet access.
- Usually provided by the local telephone company, which may act as both telco and ISP.

**Components:**

- **DSL Modem:** Located at the customer's premises.
- **DSLAM (Digital Subscriber Line Access Multiplexer):** Located at the telephone company's central office; terminates and aggregates multiple DSL connections.
- **Splitters:** Separate voice and data frequency bands.

**Working:**

- Uses **Frequency Division Multiplexing (FDM)** to carry telephone and Internet signals simultaneously over the same copper telephone line.
- Different frequency bands carry:
  - Voice telephone signals.
  - Upstream Internet data.
  - Downstream Internet data.

**Characteristics:**

- Can be asymmetric, providing different downstream and upstream rates.
- Performance depends on distance from the central office, copper-line quality and DSL technology.
- Generally provides a dedicated copper telephone loop to each subscriber.

![DSL architecture](https://lh3.googleusercontent.com/pw/AIL4fc8Mjg-m_XwafZaE4lRMp6fpu9DwIJgZkiExxghXGh9Qgxsim6HBe-fnkxqSo6HH8bP_kVqIlEti8LEkvk9E0hzqz0Z2aJ_SfQlOVK21jFqxO92JFJ_Iq5vBibrrl7OcXmegiq0N0dLzvQhKRgf0xcSt=w1920-h860-s-no)

#### B. Cable Internet

- Uses existing cable television infrastructure.
- Employs **Hybrid Fiber Coax (HFC)** architecture:
  - Fiber connects the cable headend to neighborhood optical nodes.
  - Coaxial cable connects the optical nodes to individual homes.

**Components:**

- **Cable Modem:** Connects the home network to the cable infrastructure.
- **CMTS (Cable Modem Termination System):** Located at the provider's headend or hub; manages communication with cable modems and connects the cable access network to the provider's network.

**Characteristics:**

- Supports upstream and downstream communication, with downstream rates typically higher.
- Acts as a **shared broadcast medium**.
- Multiple homes connected to the same cable segment share available bandwidth.
- The upstream channel also requires a multiple-access protocol to coordinate transmissions.

![Cable HFC architecture](https://lh3.googleusercontent.com/pw/ADCreHfdQzhpcW3Nqdx6s9Q_Z5hjTLqeWEM9okcmdCuwfbBvUoPaEZ4n9cJw4rR8iMS4wxuMWCzvzSd_4JsilUCHJ906VUKs6ayT5EcW8mkt8PXaPpphzNAfghV24ssJjVHHY3DrBNzuB5XYRlWXl2JznOOK=w1920-h934-s-no)

#### C. FTTH (Fiber to the Home)

- Uses optical fiber to provide broadband connectivity directly to residential premises.
- Can provide gigabit-per-second Internet speeds.

**Optical distribution architectures:**

- **AON (Active Optical Network):** Uses powered switching equipment to distribute network traffic.
- **PON (Passive Optical Network):** Uses passive optical splitters to distribute signals among multiple homes.

![FTTH PON architecture](https://lh3.googleusercontent.com/pw/ADCreHfDt9ikXrQ0-2QZvqlKumBfhaRU9zh5meb36d0NOPJIinODENCl24OWvCxFxU_FUoMLI08IbvQ-Goz8aEDXwKgqzvfaXZiwa5biqMD0mD9Nhf7fprl9Gp3_emoohUaZmqKwOrufobgbJCbGEDJIJprt=w1808-h902-s-no)

**PON Components:**

| Component | Function |
|---|---|
| OLT (Optical Line Terminal) | Located at the provider's central office; connects the optical access network to the provider's network. |
| Optical Splitter | Distributes downstream signals and combines upstream signals. |
| ONT (Optical Network Terminal) | Located at the customer's premises; converts optical signals into electrical signals. |

**How PON works:**

- **Downstream (OLT → Homes):**
  - The OLT transmits data through the shared optical fiber.
  - The splitter replicates the optical signal across multiple branches.
  - Multiple ONTs receive the signal and process traffic intended for their subscribers.

- **Upstream (Homes → OLT):**
  - Multiple homes transmit data through the shared optical infrastructure.
  - The OLT coordinates transmissions, typically using time-slot allocation, to prevent collisions.

#### D. 5G Fixed Wireless Access (FWA)

- Provides residential broadband through a wireless connection between a provider's 5G base station and a fixed receiver at the home.
- Uses **Customer Premises Equipment (CPE)** to receive the wireless signal.
- Beamforming can help direct radio signals towards the receiver.
- The CPE connects to a WiFi router or may include routing and WiFi functionality.

**Characteristics:**

- Provides an alternative to a wired last-mile connection.
- Performance depends on signal strength, physical obstructions, available spectrum and the number of users sharing cellular capacity.

## 2.3 Physical Media

**Physical media** are the transmission paths through which data travels between network devices.

Physical media are classified into two categories:

1. **Guided Media:** Signals travel through a solid physical medium.
2. **Unguided Media:** Signals propagate wirelessly through the atmosphere or outer space.

### 2.3.1 Guided Media

Guided media use physical cables to transmit signals.

The three major types are twisted-pair copper wire, coaxial cable and optical fiber.

#### A. Twisted-Pair Copper Wire

- Consists of two insulated copper wires twisted together to reduce electromagnetic interference and crosstalk.
- Commonly used in telephone networks and Ethernet LANs.
- Data rates depend on cable category, distance and networking standard.
- Category 6a (Cat 6a) cables support up to 10 Gbps over distances of up to 100 metres.

#### B. Coaxial Cable

- Consists of two concentric copper conductors separated by insulation.
- Commonly used in cable television and cable Internet systems.
- Provides high bandwidth and resistance to external interference.
- Can function as a **shared transmission medium**, allowing multiple end systems to receive signals carried over the same cable.
- Digital data is modulated onto radio-frequency signals for transmission over the cable.

#### C. Optical Fiber

- Transmits data as light pulses through thin strands of glass or plastic.
- Offers:
  - Very high data rates.
  - Low signal attenuation.
  - Immunity to electromagnetic interference.
- Suitable for long-distance communication and high-capacity networks.
- Commonly used in Internet backbones, submarine cables and FTTH connections.

### 2.3.2 Unguided Media

Unguided media transmit signals through the atmosphere or outer space using electromagnetic waves, without physical cables.

#### A. Terrestrial Radio Channels

- Use radio waves to transmit data wirelessly between devices.
- Commonly used in wireless LANs, mobile networks and short-range wireless communication.

Three categories of terrestrial radio channels:

1. **Short-range:** Communication over very short distances (e.g., Bluetooth).
2. **Local-area:** Wireless communication within buildings or limited geographical areas (e.g., WiFi).
3. **Wide-area:** Communication over large geographical areas (e.g., cellular networks).

**Factors affecting radio transmission:**

- **Path Loss:** Signal strength decreases as the distance between transmitter and receiver increases.
- **Shadow Fading:** Signal strength decreases due to obstacles such as buildings and trees.
- **Multipath Fading:** Signals travel through multiple paths due to reflection and scattering, potentially causing constructive or destructive interference.
- **Interference:** Other radio transmissions affect the quality of the received signal.

#### B. Satellite Communication

- Uses satellites to relay signals between geographically distant locations.
- Two major categories are:

**Geostationary Earth Orbit (GEO)**

- Satellites orbit approximately 35,786 km above the equator.
- Appear stationary relative to a point on Earth.
- Provide continuous coverage over a large geographical area.
- Introduce significant propagation delay because of the large distance travelled by signals.

**Low Earth Orbit (LEO)**

- Satellites orbit much closer to Earth than GEO satellites.
- Move relative to the Earth's surface.
- Generally provide lower signal propagation delays than GEO satellites.
- Require multiple satellites (constellations) for continuous geographical coverage.

- Satellite communication is useful for providing connectivity to remote areas where terrestrial broadband infrastructure is unavailable or difficult to deploy.

### 2.3.3 Access Technologies and Their Physical Media

| Technology         | Physical Medium                     | Main Equipment           |
| ------------------ | ----------------------------------- | ------------------------ |
| DSL                | Twisted-pair copper                 | DSL Modem, DSLAM         |
| Cable Internet     | Fiber + Coaxial cable               | Cable Modem, CMTS        |
| FTTH               | Optical fiber                       | ONT, Splitter, OLT       |
| 5G FWA             | Terrestrial radio                   | 5G Base Station, CPE     |
| Ethernet           | Twisted-pair copper / Optical fiber | Network Switch           |
| WiFi               | Terrestrial radio                   | Wireless Access Point    |
| Satellite Internet | Satellite radio links               | Satellite, User Terminal |



# 3. NETWORK CORE (INFRASTRUCTURE)

## 3.1 Switching in the Network Core

The network core consists of interconnected routers and communication links that move data between end systems.

Switching determines how data is transferred through the network from source to destination.

Two fundamental switching approaches are:
1. **Packet Switching:** Data is divided into packets that share network resources and are forwarded independently.
2. **Circuit Switching:** A dedicated communication path and network resources are reserved for the duration of a connection.
### 3.1.1 Packet Switching

Packet switching is a method of transmitting data in which messages are divided into smaller units called **packets**. Network devices forward these packets through the network towards their destination.

### Store-and-Forward Transmission

- Most packet switches use **store-and-forward** transmission.
- A router must receive the entire packet before transmitting it onto the outgoing link.
- The router temporarily stores the packet in its buffer before forwarding it.

**Transmission Delay:**

- Transmission delay is the time required to push all packet bits onto a link.
- Formula: ==🔴`L/R`==
  - `L` = Packet length in bits.
  - `R` = Link transmission rate in bits per second.

For a source and destination connected through one intermediate router (two links of equal rate R): ==🔴`d = 2L/R`==

For N links of equal rate R: ==🔴`d = N × (L/R)`==

*Assumption: These formulas calculate transmission delay only. They exclude propagation, processing and queuing delays.*

### Queuing Delays and Packet Loss

- Routers maintain **output buffers (queues)** to hold packets waiting for transmission.
- Queuing delay occurs when packets arrive faster than the outgoing link can transmit them.
- **Congestion** occurs when packet arrival demand exceeds available transmission capacity.
- **Packet loss** occurs when the buffer becomes full and incoming packets cannot be stored.

![Packet queuing and congestion](https://lh3.googleusercontent.com/pw/ADCreHfX55Xjkoab8kOtoXWB6Pz5F-CWrWrw5L4EFCw6OkzWdqMTgG54E0ZuEkveIh6dnKOvYNbfjwErwsKZvKgvWt-PqDh9Baiy-U_naufuJ4_MSsowqxExy_HUJVPfTrVjW2q_9N7vcgW3QgqDMD4RF2zK=w1806-h1130-s-no)

### Statistical Multiplexing

- Multiple users share the same transmission link.
- Link capacity is allocated dynamically as packets arrive.
- No fixed portion of the link is reserved for each user.
- This makes packet switching efficient for bursty traffic.

### Forwarding and Routing

Routers use destination IP addresses and forwarding tables to move packets through the network.

- **Forwarding:** The local process of moving a packet from an incoming interface to the appropriate outgoing interface.
- **Routing:** The network-wide process of determining paths packets should follow.
- **Forwarding tables:** Store information that helps routers select outgoing interfaces.
- **Routing protocols:** Help routers learn and update network paths and forwarding information.
### Forwarding and Routing

- **Routing:** The network-wide process of determining suitable paths from source to destination using routing algorithms and protocols.
- **Forwarding:** The local process performed by each router to move an incoming packet to the appropriate outgoing interface.
- **Forwarding Tables:** Store destination network information and corresponding next hops / outgoing interfaces.
- **Relationship:** Routing determines paths and supplies routing information used to construct forwarding tables; forwarding uses these tables to move packets towards their destinations.

**Remember:** Routing determines where packets should go; forwarding determines how the current router sends them there.

---

### 3.1.2 Circuit Switching

Circuit switching establishes a dedicated communication path between two endpoints before data transmission begins.

- Network resources, including link transmission capacity, are reserved for the duration of the connection.
- A connection typically requires a setup phase before communication.
- Traditional telephone networks are a classic example.
- If all available circuits are occupied, a new connection may be blocked.

#### Multiplexing in Circuit-Switched Networks

Circuit-switched networks commonly use two multiplexing techniques:

**1. Frequency Division Multiplexing (FDM)**

- Divides the available link bandwidth into separate frequency bands.
- Each connection receives a dedicated frequency band.
- Multiple connections can transmit simultaneously.

**2. Time Division Multiplexing (TDM)**

- Divides transmission time into repeating frames.
- Each connection receives a dedicated time slot in each frame.
- Connections take turns using the transmission link.

![FDM and TDM](https://lh3.googleusercontent.com/pw/ADCreHcnymJYAUF4Fn1TBsyIZwgZJ6JIBFewHZxR1y6w26eel_YuQjD32j5gqkJZ-NqMjqr32WXra6HCaP_Z9-HXc6oKcrzDifgPrrmuGzS7ec1I4rjT_R5SEviCfBTv0nLAHwlFcVUsi1hTgfto2b6-cU4q=w1482-h1088-s-no)

### 3.1.3 Packet Switching vs. Circuit Switching

| Packet Switching | Circuit Switching |
|---|---|
| Resources shared on demand | Resources reserved in advance |
| Uses statistical multiplexing | Uses FDM or TDM |
| No dedicated connection required | Requires connection setup |
| Queuing delays and packet loss may occur | Connection may be blocked if circuits are unavailable |
| Efficient for bursty traffic | Can waste reserved capacity during idle periods |

---

## 3.2 Networks of Networks

The Internet is a **network of networks**. Different Internet Service Providers (ISPs) connect with one another to provide global connectivity.

### ISP Network Structure

- **Access ISPs:** Connect end users, homes and organisations to the Internet.
- **Regional ISPs:** Aggregate traffic from smaller networks and connect them to larger providers.
- **Tier 1 ISPs:** Large global networks that can reach the entire Internet through their own networks and settlement-free peering arrangements with other Tier 1 networks.

The Internet is not strictly hierarchical. Networks also connect directly through peering and Internet Exchange Points.
![Internet network of networks](https://lh3.googleusercontent.com/pw/ADCreHfe3VrXVOkt6FxFDHy4qRsByO6EugEHMcLkEvVuXtz2Bz3iZW28h32W2rJs7faFriHzgxJIfbOPV2Gd5L1_0e9PqKnc_pCtjmqNN0OxeH15auTYBd17kowR13spgnTFSgBjINghCV3Ew7gDsBC8lIh5=w1920-h926-s-no)
### Transit and Peering

**Transit:**
- An ISP pays another network to carry its traffic to other parts of the Internet.
- Provides connectivity beyond the ISP's own network and peering relationships.

**Peering:**
- Two networks establish a direct connection to exchange traffic between their respective networks or customers.
- Peering may be settlement-free or involve payment, depending on the agreement.
- Reduces reliance on intermediate transit providers.

### Multihoming

- An ISP connects to multiple upstream providers or networks.
- Provides redundancy and alternative routes.
- Helps maintain connectivity if one provider or connection fails.

### Internet Exchange Points (IXPs)

- IXPs are physical locations where different networks connect and exchange Internet traffic.
- Enable direct traffic exchange between participating networks.
- Can reduce latency, transit costs and dependence on intermediate networks.

### Points of Presence (PoPs)

- A PoP is a physical location containing one or more routers belonging to a provider's network.
- Customer ISPs and other networks can connect to the provider through these locations.

### Content Provider Networks

- Large content providers, such as Google, operate their own private networks.
- These networks connect their data centres and points of presence.
- They establish direct connections with ISPs through peering and IXPs.
- This provides greater control over traffic delivery and can reduce transit costs and latency.



# 4. PERFORMANCE METRICS

Network performance is primarily evaluated through **delay, packet loss and throughput**. These metrics help determine how efficiently data travels from a source to a destination.

## 4.1 Delay and Packet Loss

### 4.1.1 Types of Nodal Delay

When a packet passes through a router, it experiences four types of delay:

1. **Processing Delay**
   - Time taken by a router to examine the packet header, identify its destination and check for bit-level errors.
   - Usually very small in modern high-speed routers.

2. **Queuing Delay**
   - Time a packet spends waiting in the router's output buffer before transmission.
   - Depends on the number of packets ahead in the queue and the traffic intensity.
   - Can increase significantly during congestion.

3. **Transmission Delay**
   - Time required to push all the packet's bits onto the outgoing link.
   - Depends on packet length and link transmission rate.

   `d_transmission = L/R`

   - `L` = Packet length in bits.
   - `R` = Link transmission rate in bits per second.

4. **Propagation Delay**
   - Time required for a bit to travel from one end of a link to the other.
   - Depends on the physical distance and propagation speed of the medium.

   `d_propagation = D/S`

   - `D` = Distance travelled.
   - `S` = Propagation speed of the medium.

![Types of nodal delay](https://lh3.googleusercontent.com/pw/ADCreHfL-nbDiTeiYVwKehMcZPCWS4vbdLyINcp3vKml8sDHzFSTYe1VwuexfmBm7WMuOcHHtZM3jBvRVSjVQPA5Nf3_UIDoQ0kpJrBEbwNwm-aBnnEFXz7mxgiKweHMy39iecCa53_7H2PxFA-5-pKN45Dq=w1920-h812-s-no)

### 4.1.2 Nodal Delay

The total delay experienced by a packet at a network node is called **nodal delay**.

`d_nodal = d_processing + d_queuing + d_transmission + d_propagation`

The four components are:

- Processing delay
- Queuing delay
- Transmission delay
- Propagation delay

### 4.1.3 Traffic Intensity

Traffic intensity helps estimate the extent of congestion at a router.

`Traffic Intensity = La/R`

Where:

- `L` = Average packet length in bits.
- `a` = Average packet arrival rate in packets per second.
- `R` = Link transmission rate in bits per second.

**Interpretation:**

- `La/R < 1`: Average arrival rate is below the link's transmission capacity.
- `La/R → 1`: The link is approaching full utilisation; queuing delay can increase sharply.
- `La/R > 1`: Incoming traffic exceeds the link's service capacity; the queue cannot remain stable indefinitely under sustained conditions.

![Traffic intensity and queuing delay](https://lh3.googleusercontent.com/pw/ADCreHd2b-31EKHc-W0Ah_HtMogmvFSs7LCK5p-2s6gK7o4h2dv7yao9fDUTvge6xrDnoPiVzIlly5XMmSi-l-sLOQST4M6NFGPxk7GSChBXEqVrqqEJD_ZESJ2vL-SSSzsXRw8dMtxXjAUJUIHuei8cA2j7=w1092-h888-s-no)

### 4.1.4 Packet Loss

- Routers use finite-capacity output buffers to temporarily store packets waiting for transmission.
- When packets arrive faster than they can be transmitted, the queue grows.
- If the buffer becomes full, newly arriving packets may be discarded.
- This is called **packet loss**.
- Higher-level protocols, such as TCP, can detect and retransmit lost data.

### 4.1.5 End-to-End Delay

End-to-end delay is the total time taken by a packet to travel from its source to its destination.

It includes the delays encountered along the entire path.

`d_end-to-end = Sum of all nodal delays along the path`

The total depends on:

- Number of routers and links traversed.
- Processing and queuing delays at routers.
- Transmission delays on links.
- Propagation delays across links.

### 4.1.6 Transmission Delay vs. Propagation Delay

These two concepts are fundamentally different:

| Transmission Delay | Propagation Delay |
|---|---|
| Time to push all packet bits onto a link | Time for a bit to travel across a link |
| Depends on packet length and transmission rate | Depends on distance and propagation speed |
| `L/R` | `D/S` |

**Remember:** Transmission delay concerns putting bits onto the link; propagation delay concerns bits travelling through the link.

### 4.1.7 Traceroute

- Traceroute is a diagnostic tool used to identify the routers along a network path and measure their round-trip times (RTTs).
- It sends probe packets with progressively increasing TTL (IPv4) or Hop Limit (IPv6) values.
- Each router decreases the TTL or Hop Limit.
- When the value reaches zero, the router normally returns an ICMP Time Exceeded message.
- The source records the round-trip time for the response.
- Repeating this process reveals successive routers along the path.

**Asterisk (*) in Traceroute:**

- An asterisk indicates that a probe did not receive a response before the timeout.
- Possible reasons include packet loss, ICMP filtering or rate limiting.
- An asterisk does not necessarily mean that the router is failing to forward packets.

---

## 4.2 Throughput

Throughput is the rate at which data is successfully delivered from a source to a destination.

### 4.2.1 Average Throughput

If a file contains `F` bits and the receiver obtains the complete file in `T` seconds:

`Average Throughput = F/T`

- `F` = Total file size in bits.
- `T` = Total transfer time in seconds.

The unit of throughput is bits per second (bps).

### 4.2.2 Instantaneous vs. Average Throughput

- **Instantaneous Throughput:** The data delivery rate at a particular instant.
- **Average Throughput:** The total amount of data delivered divided by the total transfer time.

### 4.2.3 Bottleneck Link

In a simple network with two links connecting a source and destination, the throughput is limited by the slower link.

`Throughput = min{Rc, Rs}`

Where:

- `Rc` = Transmission rate of the client-side link.
- `Rs` = Transmission rate of the server-side link.

The slower link is called the **bottleneck link**.

### 4.2.4 Multiple-Link Networks

- In a path containing multiple links, the maximum achievable throughput is generally limited by the link with the lowest available capacity.
- This is the bottleneck of the end-to-end path.
- Other traffic sharing a link can reduce the capacity available to a particular data flow.

### 4.2.5 Access Network and Intervening Traffic

- The access network can be a major bottleneck because it connects an end system to the wider Internet.
- Core network links often have higher capacities, but this is not guaranteed for every path.
- Throughput depends on available link capacity, competing traffic and network conditions.

---

## 4.3 Key Relationships and Formulas

| Concept | Formula | Meaning |
|---|---|---|
| Transmission Delay | `L/R` | Time to transmit all packet bits |
| Propagation Delay | `D/S` | Time for bits to travel across a link |
| Nodal Delay | `d_proc + d_queue + d_trans + d_prop` | Total delay at a node |
| Traffic Intensity | `La/R` | Relationship between arrival demand and link capacity |
| End-to-End Delay | `Sum of nodal delays` | Total delay along the path |
| Average Throughput | `F/T` | Data delivered per unit time |
| Two-Link Throughput | `min{Rc, Rs}` | Rate determined by the bottleneck link |


# 5. PROTOCOL LAYERS & ARCHITECTURE

Protocol layering organizes network communication into separate layers, with each layer responsible for specific functions. Each layer provides services to the layer above and uses services provided by the layer below.

## 5.1 Protocol Layering

### Layering Concept

- Network communication involves multiple tasks, such as data representation, reliable delivery, addressing and physical transmission.
- Protocol layering divides these tasks into manageable levels.
- Each layer performs specific functions and communicates logically with its corresponding layer on another device.
- Together, these layers enable end-to-end network communication.

### Layers, Services and Protocols

- **Layer:** An organisational level responsible for specific networking functions.
- **Service:** Defines what a layer provides to the layer immediately above it.
- **Protocol:** Defines the rules and message formats used by corresponding entities at the same layer on different devices.

### Advantages of Layering

- **Modularity:** Divides complex network communication into manageable components.
- **Ease of maintenance:** Individual protocols or components can be updated without redesigning the entire architecture, provided interfaces remain compatible.
- **Standardisation:** Allows different hardware and software systems to communicate using common protocols.
- **Simplified design:** Provides a structured way to understand and develop network systems.

### Drawbacks of Layering

- **Function duplication:** Similar functionality may be implemented at multiple layers.
- **Information dependency:** Some operations benefit from information belonging to other layers.
- **Performance overhead:** Additional headers and processing can increase overhead.
- **Limited optimisation:** Strict separation between layers can sometimes restrict cross-layer optimisation.

### Implementation of Layers

- Network protocols can be implemented in software, hardware or a combination of both.
- Application and transport layer functionality is commonly implemented in software.
- Link and physical layer functionality often involves network-interface hardware, firmware and software drivers.
- Network-layer functions can also be implemented through both software and specialised hardware.

---

## 5.2 Internet Protocol Stack

The Internet protocol stack consists of **five layers**, each performing a specific function in network communication.

### 5.2.1 Application Layer

- Provides network services to applications running on end systems.
- Defines how applications exchange messages over a network.
- Protocols include:
  - HTTP / HTTPS – Web communication.
  - DNS – Domain name resolution.
  - SMTP – Email transmission.

**Data Unit:** Message

### 5.2.2 Transport Layer

- Provides logical communication between application processes running on different hosts.
- Supports process-to-process data delivery.
- Performs functions such as segmentation, multiplexing and demultiplexing.
- TCP provides reliable, connection-oriented data transfer.
- UDP provides connectionless data transfer with minimal protocol overhead.

**Protocols:** TCP, UDP

**Data Unit:** Segment (TCP) / Datagram (UDP)

### 5.2.3 Network Layer

- Responsible for moving packets from the source host to the destination host across interconnected networks.
- Provides logical addressing through IP addresses.
- Determines how packets travel through the network.
- Routers operate primarily at this layer.

**Protocol:** IP

**Data Unit:** Datagram (IP Packet)

### 5.2.4 Link Layer

- Transfers data between directly connected network interfaces over a single link.
- Encapsulates network-layer datagrams into frames.
- Handles link-level addressing and may provide error detection and medium access control.
- Switches primarily operate at this layer.

**Examples:** Ethernet, Wi-Fi

**Data Unit:** Frame

### 5.2.5 Physical Layer

- Transfers individual bits across a physical communication medium.
- Defines the characteristics of the physical transmission, including signal representation, transmission and interfaces.
- Uses guided media (copper and optical fibre) and unguided media (radio waves).

**Data Unit:** Bits

### Internet Protocol Stack — Summary

| Layer | Primary Function | Examples | Data Unit |
|---|---|---|---|
| Application | Network services for applications | HTTP, DNS, SMTP | Message |
| Transport | Process-to-process delivery | TCP, UDP | Segment / Datagram |
| Network | Host-to-host packet delivery | IP | Datagram |
| Link | Transfer over a single link | Ethernet, Wi-Fi | Frame |
| Physical | Transmission of individual bits | Copper, Fibre, Radio | Bits |

---

## 5.3 OSI Reference Model

The **Open Systems Interconnection (OSI) model** is a conceptual framework developed by the International Organization for Standardization (ISO) to describe network communication through seven layers.

### Seven Layers of the OSI Model

| Layer | Name | Primary Responsibility |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data representation, encryption and compression |
| 5 | Session | Establishment, management and synchronisation of sessions |
| 4 | Transport | End-to-end process communication |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Node-to-node delivery over a link |
| 1 | Physical | Transmission of bits |

### OSI vs. Internet Protocol Stack

- The OSI model contains seven layers.
- The Internet protocol stack contains five layers.
- The OSI Presentation and Session layer functions are generally incorporated into the Internet stack's Application Layer.
- The OSI model is primarily a reference model, whereas the Internet protocol stack describes the architecture used by the Internet.

| OSI Model | Internet Protocol Stack |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Network |
| Data Link | Link |
| Physical | Physical |

---

## 5.4 Encapsulation and Decapsulation

### 5.4.1 Encapsulation

Encapsulation is the process of adding protocol-specific control information as data moves down the protocol stack at the sender.

- Each layer receives data from the layer above.
- It adds its own header containing information required by its protocol.
- The resulting data unit is passed to the next lower layer.
- The link layer may also add a trailer for functions such as error detection.

### Encapsulation Process

| Layer | Operation | Resulting Data Unit |
|---|---|---|
| Application | Creates application data | Message |
| Transport | Adds transport header | Segment |
| Network | Adds IP header | Datagram |
| Link | Adds link header and possibly trailer | Frame |
| Physical | Transmits the data as signals | Bits |

**Encapsulation sequence:**

`Message → Segment → Datagram → Frame → Bits`

### 5.4.2 Decapsulation

Decapsulation is the reverse process performed at the receiving end.

- The physical layer receives the transmitted bits.
- The link layer reconstructs the frame and processes its header and trailer.
- The network layer processes the IP datagram.
- The transport layer processes the segment and delivers data to the appropriate application process.
- The application layer receives the original application message.

**Decapsulation sequence:**

`Bits → Frame → Datagram → Segment → Message`

### 5.4.3 Protocol Data Units (PDUs)

A Protocol Data Unit (PDU) is the data unit exchanged or processed at a particular protocol layer.

| Layer | PDU |
|---|---|
| Application | Message |
| Transport | Segment / Datagram |
| Network | Datagram |
| Link | Frame |
| Physical | Bits |

### 5.4.4 Headers and Trailers

- **Header:** Control information added before the payload by a protocol layer.
- **Payload:** The actual data carried by a protocol data unit.
- **Trailer:** Control information appended after the payload, commonly used for link-layer error detection.

### 5.4.5 Encapsulation Across Routers

- The sender encapsulates application data as it moves down the protocol stack.
- Routers examine the network-layer datagram to determine where to forward it.
- At each outgoing link, the router encapsulates the datagram in a new link-layer frame suitable for that link.
- The destination host decapsulates the data and delivers it to the receiving application.

**Important:** Link-layer frames generally change at every network hop, while the IP datagram is forwarded across the network (subject to operations such as fragmentation, where applicable).

---

## 5.5 Master Conceptual Summary

- **Layering:** Divides network communication into manageable functional levels.
- **Service:** Describes what one layer offers to the layer above.
- **Protocol:** Defines communication rules between corresponding entities.
- **Protocol Stack:** A collection of protocols organised into layers.
- **Encapsulation:** Adding protocol control information as data moves down the stack.
- **Decapsulation:** Processing and removing protocol control information as data moves up the stack.
- **PDU:** The data unit associated with a particular protocol layer.

# 6. NETWORKS UNDER ATTACK

The Internet connects millions of devices and networks that do not necessarily trust one another. This creates opportunities for attackers to compromise hosts, disrupt services, intercept communications and impersonate other systems.

## 6.1 Malware

**Malware (Malicious Software)** refers to software designed to damage, disrupt, exploit or gain unauthorised access to computer systems.

### Self-Replicating Malware

- Some malware is self-replicating, meaning it can reproduce and spread from one infected host to another.
- It can spread across networks and infect additional systems.
- Rapid propagation can result in a large number of compromised hosts.

### Botnets

- A **botnet** is a collection of compromised devices controlled remotely by an attacker.
- Individual compromised devices are often called bots or zombies.
- Attackers can use botnets to distribute spam, steal information or launch Distributed Denial-of-Service (DDoS) attacks.

---

## 6.2 Denial-of-Service (DoS) Attacks

A **Denial-of-Service (DoS) attack** attempts to make a network, server or service unavailable to legitimate users.

### Types of DoS Attacks

**1. Vulnerability Attacks**

- Exploit vulnerabilities in software or network protocols.
- May cause a system or application to crash or behave incorrectly.
- Can disrupt service without necessarily overwhelming the network with traffic.

**2. Bandwidth Flooding**

- Overwhelms the victim's network connection with excessive traffic.
- Consumes available bandwidth.
- Prevents legitimate traffic from reaching the destination.

**3. Connection Flooding**

- Creates excessive connection requests or connections.
- Consumes server resources, such as connection state, memory and processing capacity.
- Prevents the server from handling legitimate users.

### Distributed Denial-of-Service (DDoS)

- A **DDoS attack** is a DoS attack launched from multiple compromised devices or sources.
- Attackers may use botnets to generate traffic simultaneously.
- Distributed traffic makes the attack harder to filter based on a single source.
- The objective is to exhaust the victim's bandwidth or system resources, disrupting service availability.

---

## 6.3 Packet Sniffing

**Packet sniffing** is the process of capturing and examining copies of packets travelling through a network.

- A packet sniffer observes network traffic to collect information.
- It is generally a **passive attack** because the attacker monitors communication without necessarily modifying or disrupting it.
- Unencrypted traffic may expose sensitive information, such as passwords or messages.
- Wireless networks can be particularly vulnerable because radio transmissions may be received by nearby devices.
- Passive sniffing can be difficult to detect because the attacker does not need to alter network traffic.

### Cryptography as a Defence

- Cryptography helps protect communication against eavesdropping.
- Encryption converts readable data (plaintext) into an unreadable form (ciphertext).
- An attacker may capture encrypted packets but cannot readily understand their contents without the required decryption key.
- Encryption protects data confidentiality, but does not necessarily hide all communication metadata.

---

## 6.4 IP Spoofing and Endpoint Authentication

### IP Spoofing

- **IP spoofing** is the act of forging the source IP address in a packet.
- The packet is made to appear as though it originated from another host.
- Attackers may use spoofed addresses to hide their origin or impersonate another system.
- The source IP address alone cannot establish the actual identity of the sender.

### Endpoint Authentication

- **Endpoint authentication** verifies the identity of a communicating endpoint.
- It helps a receiver establish that it is communicating with the intended entity.
- Authentication mechanisms can use cryptographic techniques to verify identity.
- IP addresses alone should not be treated as proof of identity.

**Important distinction:**

- IP spoofing: Falsifying the claimed source IP address.
- Endpoint authentication: Verifying the identity of the communicating entity.

---


## 6.5 Master Conceptual Distinctions

- **DoS vs. DDoS:** DoS describes the denial-of-service objective; DDoS achieves it through multiple distributed sources.
- **Packet Sniffing vs. IP Spoofing:** Sniffing observes network traffic; spoofing falsifies source-address information.
- **Encryption vs. Authentication:** Encryption protects confidentiality; authentication verifies identity.
- **Malware vs. Botnet:** Malware is malicious software; a botnet is a network of compromised devices controlled by an attacker.

