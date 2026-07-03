# Research Report: Common Network Security Threats

## Table of Contents
1. Introduction
2. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS) Attacks
3. Man-in-the-Middle (MITM) Attacks
4. Spoofing Attacks
5. Comparative Summary
6. General Preventive Measures
7. Conclusion
8. References

---

## 1. Introduction
Network security threats target the confidentiality, integrity, and availability of data as it moves across a network. This report examines three of the most common categories of network attacks — DoS/DDoS, MITM, and spoofing — explaining their mechanics, real-world impact, and how organizations can defend against them.

---

## 2. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS) Attacks

### How It Works
A DoS attack floods a target system, service, or network with excessive traffic or malformed requests until it can no longer respond to legitimate users. A DDoS attack achieves the same goal using a large number of distributed sources — typically a botnet of compromised devices — making it far harder to block since traffic originates from thousands of different IP addresses simultaneously.

Common techniques include:
- **Volumetric attacks** (e.g., UDP floods) that saturate available bandwidth
- **Protocol attacks** (e.g., SYN floods) that exhaust server connection tables
- **Application-layer attacks** (e.g., HTTP floods) that overwhelm a specific application with seemingly legitimate requests

### Impact
- Service downtime and loss of revenue for online businesses
- Reputational damage and loss of customer trust
- Can act as a smokescreen for other attacks occurring simultaneously

### Real-World Example
In 2016, the **Mirai botnet** compromised hundreds of thousands of insecure IoT devices (cameras, routers) and used them to launch a massive DDoS attack against DNS provider Dyn, taking down major websites including Twitter, Netflix, and Reddit for several hours.

### Mitigation
- Deploy DDoS protection/scrubbing services (e.g., cloud-based traffic filtering)
- Use rate limiting and traffic anomaly detection
- Maintain redundant infrastructure and load balancing
- Keep IoT and network devices patched to prevent them from being recruited into botnets

---

## 3. Man-in-the-Middle (MITM) Attacks

### How It Works
In a MITM attack, an adversary secretly intercepts and possibly alters communication between two parties who believe they are communicating directly with each other. This can happen through:
- **ARP spoofing** on a local network to reroute traffic through the attacker's machine
- **Rogue Wi-Fi access points** that mimic legitimate networks
- **DNS spoofing** to redirect victims to malicious servers
- **SSL stripping** to downgrade HTTPS connections to unencrypted HTTP

### Impact
- Theft of sensitive data such as login credentials, session tokens, and financial information
- Ability to inject malicious content into legitimate traffic
- Compromise of trust in otherwise "secure" connections

### Real-World Example
Attackers have repeatedly set up fake public Wi-Fi hotspots in airports and cafés (often named to resemble legitimate networks) to intercept unencrypted traffic from unsuspecting users connecting their laptops and phones.

### Mitigation
- Enforce HTTPS/TLS everywhere and use HSTS to prevent downgrade attacks
- Use VPNs on untrusted networks
- Implement certificate pinning for sensitive applications
- Use static ARP entries or dynamic ARP inspection on critical internal networks
- Educate users to avoid unknown/public Wi-Fi networks for sensitive transactions

---

## 4. Spoofing Attacks

### How It Works
Spoofing involves falsifying data to disguise an attacker's identity as a trusted entity. Common variants:
- **IP spoofing** — forging the source IP address of packets to hide the attacker's origin or impersonate a trusted host
- **Email spoofing** — forging the "From" header so a message appears to come from a trusted sender (commonly used in phishing)
- **DNS spoofing (cache poisoning)** — corrupting DNS resolver records to redirect users to malicious sites
- **MAC spoofing** — changing a device's MAC address to bypass network access controls or impersonate another device

### Impact
- Enables further attacks such as phishing, session hijacking, and unauthorized network access
- Undermines trust-based access controls (IP allow-lists, MAC filtering)
- Can facilitate large-scale fraud (e.g., Business Email Compromise)

### Real-World Example
Business Email Compromise (BEC) scams frequently use spoofed sender addresses that closely resemble a company executive's real email, tricking employees into wiring funds to attacker-controlled accounts — costing organizations billions of dollars annually according to FBI IC3 reports.

### Mitigation
- Implement **SPF, DKIM, and DMARC** to prevent email spoofing
- Use ingress/egress filtering on routers to block obviously spoofed IP packets (BCP 38)
- Enable **DNSSEC** to protect against DNS spoofing
- Use 802.1X port-based network access control to reduce the effectiveness of MAC spoofing

---

## 5. Comparative Summary

| Threat | Primary Goal | Typical Target | Key Defense |
|---|---|---|---|
| DoS/DDoS | Disrupt availability | Servers, network bandwidth | Rate limiting, scrubbing services |
| MITM | Intercept/alter data in transit | Communication channel | TLS everywhere, VPN |
| Spoofing | Impersonate a trusted identity | Email, IP, DNS, MAC | SPF/DKIM/DMARC, DNSSEC, filtering |

---

## 6. General Preventive Measures
- Keep all systems, firmware, and software patched
- Segment networks to limit lateral movement
- Apply the principle of least privilege
- Deploy intrusion detection/prevention systems (IDS/IPS)
- Conduct regular security awareness training for staff
- Perform periodic vulnerability assessments and penetration testing

---

## 7. Conclusion
DoS/DDoS, MITM, and spoofing attacks each exploit different weaknesses — availability, confidentiality of data in transit, and trust in identity, respectively. A layered defense strategy combining technical controls (encryption, filtering, authentication protocols) with organizational practices (patching, monitoring, user training) significantly reduces exposure to all three threat categories.

---

## 8. References
- CISA (Cybersecurity & Infrastructure Security Agency) — Security Tips and Advisories
- OWASP — Testing Guide (MITM and related sections)
- FBI Internet Crime Complaint Center (IC3) Annual Reports
- NIST Special Publication 800-61 — Computer Security Incident Handling Guide
