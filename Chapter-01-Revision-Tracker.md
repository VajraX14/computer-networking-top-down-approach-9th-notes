[[Chap 1 Master Notes]]

# Chapter 1 Tracker — Computer Networks and the Internet
#revision #computer-networks

## 01. Internet Architecture & Network Edge

- [ ] **End System / Host** — Computing device connected to a network that runs applications.
- [ ] **Client vs Server** — Client initiates requests; server provides services.
- [ ] **Data Center** — Facility containing hosts, racks and TOR switches.
- [ ] **Distributed Applications** — Applications running across multiple networked end systems.
- [ ] **Socket Interface** — OS API through which applications send and receive network data.
- [ ] **Protocol** — Defines message format, order and actions on transmission/reception.

## 02. Access Networks & Physical Media

- [ ] **Access Network** — Connects an end system to its first (edge) router.
- [ ] **DSL** — Broadband using telephone copper lines.
- [ ] **Cable / HFC** — Hybrid fiber-coaxial broadband.
- [ ] **FTTH** — Optical fiber extended directly to the home.
- [ ] **Ethernet** — Wired LAN technology.
- [ ] **Wi-Fi** — Wireless LAN using radio waves.
- [ ] **Guided Media** — Twisted-pair copper, coaxial cable, optical fiber.
- [ ] **Unguided Media** — Terrestrial radio and satellite communication.

## 03. Network Core & Switching

- [ ] **Network Core** — Interconnected packet switches and communication links.
- [ ] **Packet Switching** — Messages divided into packets; resources shared dynamically.
- [ ] **Statistical Multiplexing** — Dynamic sharing of link capacity.
- [ ] **Store-and-Forward** — Entire packet must arrive before forwarding begins.
- [ ] **Circuit Switching** — Dedicated resources reserved for a communication session.
- [ ] **FDM vs TDM** — Frequency Division vs Time Division Multiplexing.
- [ ] **Forwarding Table** — Maps destination IP prefixes to outgoing interfaces.
- [ ] **Routing Protocol** — Determines paths and helps populate forwarding tables.
- [ ] **ISP Hierarchy** — Access ISPs, regional ISPs, Tier-1 ISPs, IXPs and content provider networks.

## 04. Network Performance: Delay, Loss & Throughput

### A. Delay

- [ ] **Nodal Delay** — Total delay at a router.
  - [ ] `d_nodal = d_proc + d_queue + d_trans + d_prop`
- [ ] **Processing Delay** — Header inspection, error checking and output-link selection.
- [ ] **Queuing Delay** — Waiting time in the router's buffer.
- [ ] **Transmission Delay** — Time to push all packet bits onto a link.
  - [ ] `d_trans = L / R`
- [ ] **Propagation Delay** — Time for a bit to travel through the physical medium.
  - [ ] `d_prop = d / s`

### B. Loss & Throughput

- [ ] **Traffic Intensity** — Relationship between packet arrival rate and link rate.
  - [ ] `I = (L × a) / R`
  - [ ] `I → 1` — Queuing delay can increase sharply.
  - [ ] `I > 1` — Sustained overload.
- [ ] **Packet Loss** — Packets dropped when buffers are full.
- [ ] **Throughput** — Rate at which data is successfully received (bits/sec).
- [ ] **Bottleneck Link** — Lowest-capacity link constraining end-to-end throughput.

## 05. Protocol Layering & Architecture

- [ ] **Protocol Stack** — Five-layer Internet architecture.

| Layer | Function | Examples | PDU |
|---|---|---|---|
| Application | Network applications | HTTP, SMTP, DNS | Message |
| Transport | Process-to-process delivery | TCP, UDP | Segment |
| Network | Host-to-host delivery | IP | Datagram |
| Link | Node-to-node delivery | Ethernet, Wi-Fi | Frame |
| Physical | Raw bit transmission | Physical media | Bits |

- [ ] **Encapsulation** — Headers added as data moves down the stack.
- [ ] **Decapsulation** — Headers processed/removed as data moves up the stack.
- [ ] **Header** — Control information added by a protocol layer.
- [ ] **Payload** — Data carried by that layer.

## 06. Network Security Foundations

- [ ] **Malware** — Malicious software: spyware, trojans and ransomware.
- [ ] **Botnet** — Network of compromised hosts controlled by an attacker.
- [ ] **DoS** — Attack that overwhelms a service or network resource.
- [ ] **DDoS** — Distributed attack using multiple compromised systems.
- [ ] **Packet Sniffing** — Capturing and inspecting network packets.

## 07. Conceptual Comparisons

- [ ] Network Edge vs Network Core
- [ ] Access Network vs Core Network
- [ ] Packet Switching vs Circuit Switching
- [ ] FDM vs TDM
- [ ] Transmission Delay vs Propagation Delay
- [ ] Processing Delay vs Queuing Delay
- [ ] Routing vs Forwarding
- [ ] Bandwidth vs Throughput
- [ ] Guided vs Unguided Media
- [ ] Encapsulation vs Decapsulation
- [ ] DoS vs DDoS

## 08. Formula Revision

- [ ] Nodal Delay: `d_nodal = d_proc + d_queue + d_trans + d_prop`
- [ ] Transmission Delay: `d_trans = L / R`
- [ ] Propagation Delay: `d_prop = d / s`
- [ ] Traffic Intensity: `I = (L × a) / R`

### Variables

- [ ] L = Packet length (bits)
- [ ] R = Link transmission rate (bits/sec)
- [ ] d = Physical distance (metres)
- [ ] s = Propagation speed (metres/sec)
- [ ] a = Average packet arrival rate (packets/sec)

## 09. Revision Tracker

- [ ] First Reading
- [ ] First Revision
- [ ] Second Revision
- [ ] Formula Recall
- [ ] Conceptual Comparisons
- [ ] Active Recall Without Notes
- [ ] Explain Internet architecture from memory
