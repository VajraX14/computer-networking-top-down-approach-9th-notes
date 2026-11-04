# 6. NETWORKS UNDER ATTACK

The Internet connects millions of devices and networks that do not necessarily trust one another. This creates opportunities for attackers to compromise hosts, disrupt services, intercept communications and impersonate other systems.

## 6.1 Malware

**Malware (Malicious Software)** refers to software designed to damage, disrupt, exploit or gain unauthorised access to computer systems.

### Consequences of Malware

Malware can:
- Delete or corrupt files.
- Steal sensitive information, including passwords and personal data.
- Gain unauthorised control over compromised hosts.
- Turn compromised devices into part of botnets.
- Disrupt normal system and network operations.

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

## 6.5 Key Concepts Summary

| Concept | Main Idea |
|---|---|
| Malware | Software designed to cause harm or gain unauthorised access |
| Self-Replicating Malware | Malware that can reproduce and spread to other hosts |
| Botnet | Collection of compromised devices controlled by an attacker |
| DoS | Attack intended to make a service unavailable |
| DDoS | DoS attack launched from multiple sources |
| Packet Sniffing | Capturing and examining network packets |
| Cryptography | Protecting information through techniques such as encryption |
| IP Spoofing | Forging the source IP address of a packet |
| Endpoint Authentication | Verifying the identity of a communicating endpoint |

## 6.6 Master Conceptual Distinctions

- **DoS vs. DDoS:** DoS describes the denial-of-service objective; DDoS achieves it through multiple distributed sources.
- **Packet Sniffing vs. IP Spoofing:** Sniffing observes network traffic; spoofing falsifies source-address information.
- **Encryption vs. Authentication:** Encryption protects confidentiality; authentication verifies identity.
- **Malware vs. Botnet:** Malware is malicious software; a botnet is a network of compromised devices controlled by an attacker.