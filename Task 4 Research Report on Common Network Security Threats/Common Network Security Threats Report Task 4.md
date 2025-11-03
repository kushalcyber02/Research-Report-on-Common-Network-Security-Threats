### **Common Network Security Threats:** Analysis of DoS, MITM, and Spoofing Attacks and Mitigation Strategies

### 

**Internship Program:** Oasis Infobyte – Cybersecurity Internship

**Submitted By:**   
Kushal Neve  
Cybersecurity Intern

![][image1]

**Organization:** Oasis Infobyte  
 **Domain:** Cybersecurity and Information Protection

## **Table of Contents**

1. Introduction…………………………………………………………	 03   

2. Denial of Service (DoS) Attacks……………………………………..        04

   * 2.1 Mechanism and Operation

   * 2.2 Impact on Network Availability

   * 2.3 Mitigation Strategies

   * 2.4 Real-World Case Study

3. Man-in-the-Middle (MITM) Attacks…………………………………        06 

   * 3.1 Mechanism and Operation

   * 3.2 Impact on Data Confidentiality

   * 3.3 Mitigation Strategies

   * 3.4 Real-World Case Study

4. Spoofing Attacks……………………………………………………..      08

   * 4.1 Mechanism and Operation

   * 4.2 Impact on Trust and Security Filters

   * 4.3 Mitigation Strategies

   * 4.4 Real-World Case Study

5. Conclusion……………………………………………………………     10

6. References…………………………………………………………….     11  
   

**1\. Introduction**

### **Purpose of the Report**

The main goal of this report is to explore and analyze common network security threats that pose significant risks to organizations and individuals in the digital era. The report discusses the mechanisms, impacts, and mitigation techniques for Denial of Service (DoS), Man-in-the-Middle (MITM), and Spoofing attacks. These are among the most prevalent and dangerous threats targeting modern networks. Understanding them helps cybersecurity professionals build more robust and resilient systems.

### **Scope**

This research focuses on three major forms of cyber threats:

* Denial of Service (DoS): Attacks designed to overload and shut down systems.

* Man-in-the-Middle (MITM): Attacks that intercept and manipulate communication between parties.

* Spoofing Attacks: Techniques that impersonate trusted sources to bypass security mechanisms.

### **Context**

With increasing dependence on internet connectivity and cloud-based services, cybersecurity has become a global priority. From financial institutions to healthcare and government networks, cyber threats can cause massive operational and reputational damage. Hence, learning about these attacks is critical for implementing strong preventive and response strategies.

## **2\. Denial of Service (DoS) Attacks**

### **2.1 Mechanism and Operation**

A Denial of Service (DoS) attack floods a system, network, or server with excessive requests, consuming its resources until it becomes incapable of handling legitimate traffic. Attackers exploit vulnerabilities in communication protocols or send massive volumes of junk traffic to crash or freeze systems.  
 In contrast, a Distributed Denial of Service (DDoS) attack leverages multiple compromised systems, known as *botnets*, to generate traffic from various locations simultaneously, making it harder to trace and mitigate. DDoS attacks often use amplification methods like DNS amplification or SYN floods to multiply their impact.

### **2.2 Impact on Network Availability**

* Service Disruption: Websites, servers, and applications become inaccessible to genuine users.

* Financial Damage: Businesses lose revenue during downtime and spend heavily on recovery efforts.

* Reputational Harm: Customers lose confidence in an organization’s ability to secure its systems.

* Collateral Impact: Network infrastructure and partner systems may also suffer secondary outages.

* Operational Delays: Organizations face interruptions in communication and workflow continuity.

### **2.3 Mitigation Strategies**

* Rate Limiting: Restricting excessive requests from a single source to prevent flooding.

* Traffic Filtering: Using firewalls, intrusion detection systems (IDS), and web application firewalls (WAFs) to identify and block malicious packets.

* Load Balancing and Redundancy: Distributing incoming traffic across multiple servers reduces load concentration.

* Content Delivery Networks (CDNs): Platforms like Cloudflare absorb high-volume attacks.

* Network Monitoring and Anomaly Detection: Continuous traffic analysis helps detect early attack indicators.

* Incident Response Plans: Predefined recovery strategies reduce downtime and losses.

### **2.4 Real-World Case Study**

The October 2016 Dyn DNS DDoS attack disrupted major platforms including Twitter, GitHub, and Spotify. The attack, executed using the Mirai botnet, infected millions of IoT devices like routers and cameras to send massive traffic toward Dyn’s servers. The event highlighted the vulnerabilities in IoT ecosystems and the devastating potential of DDoS attacks.

## **3\. Man-in-the-Middle (MITM) Attacks**

### **3.1 Mechanism and Operation**

A Man-in-the-Middle (MITM) attack occurs when an attacker secretly intercepts and possibly modifies communication between two parties who believe they are directly interacting with each other. The attacker acts as a “bridge,” relaying messages while reading or altering the data in transit.  
 Common MITM techniques include:

* ARP Spoofing: Sending falsified ARP messages to link the attacker’s MAC address to the victim’s IP.

* DNS Spoofing: Redirecting traffic to fake websites by altering DNS responses.

* HTTPS Downgrade Attacks: Forcing users to connect via unsecured HTTP to capture sensitive data.

### **3.2 Impact on Data Confidentiality**

* Eavesdropping: Attackers can listen to sensitive communications like passwords or financial data.

* Data Manipulation: Transmitted messages can be modified before reaching the recipient.

* Session Hijacking: Attackers gain control of active sessions, impersonating legitimate users.

* Identity Theft: Stolen credentials can be used for fraud or unauthorized access.

* Legal and Compliance Issues: Organizations may face penalties for data breaches.

### **3.3 Mitigation Strategies**

* End-to-End Encryption: Implement TLS/SSL protocols to secure communication channels.

* Virtual Private Networks (VPNs): Encrypt all traffic between clients and servers, especially on public Wi-Fi.

* Strong Authentication: Employ multi-factor authentication (MFA) and robust session management.

* Secure DNS with DNSSEC: Prevents DNS spoofing by verifying domain authenticity.

* Awareness and Training: Educating users about phishing and insecure Wi-Fi connections.

### **3.4 Real-World Case Study**

In 2017, a global MITM campaign named Operation Manul targeted journalists and human rights activists using fake SSL certificates and spear-phishing emails. Attackers used ARP and DNS spoofing techniques to intercept login credentials from Gmail and Yahoo accounts, demonstrating how social engineering combined with MITM tactics can compromise even secure services.

## 

## 

## 

## 

## 

## 

## 

## 

## 

## 

## **4\. Spoofing Attacks**

### **4.1 Mechanism and Operation**

Spoofing is a deceptive practice where an attacker falsifies identity information to appear as a legitimate or trusted source.  
 Common types include:

* IP Spoofing: Forging the source IP address to bypass security filters or impersonate trusted hosts.

* MAC Spoofing: Modifying a device’s MAC address to gain unauthorized network access.

* Email Spoofing: Sending fraudulent emails that mimic legitimate organizations to trick recipients.

Attackers often use spoofing as part of larger attacks, such as DDoS or phishing campaigns, to bypass authentication or mislead users.

### **4.2 Impact on Trust and Security Filters**

* Firewall Evasion: Attackers can bypass IP-based security rules.

* Unauthorized Access: Gaining entry into private networks or systems.

* Phishing and Scams: Users are tricked into sharing credentials or downloading malware.

* Reputational Damage: Spoofed emails can harm the credibility of legitimate organizations.

* Data Leakage: Sensitive information can be exfiltrated under false pretenses.

### **4.3 Mitigation Strategies**

* Ingress/Egress Filtering: Ensures packets contain valid source addresses.

* Sender Policy Framework (SPF): Validates the authenticity of email senders.

* DKIM and DMARC: Cryptographically verify legitimate domains for email communications.

* DNSSEC: Protects against DNS spoofing attacks.

* Authentication and Access Controls: Ensures only verified users and systems can communicate.

* Regular Security Audits: Helps identify spoofing vulnerabilities and misconfigurations.

### **4.4 Real-World Case Study**

During the COVID-19 pandemic in 2020, cybercriminals launched a massive email spoofing campaign posing as the World Health Organization (WHO). The attackers sent millions of emails containing malicious attachments disguised as virus safety guidelines. Many users, believing the emails were legitimate, unknowingly installed malware, illustrating the devastating effectiveness of spoofing in social engineering attacks.

## 

## 

## 

## 

## 

## 

## 

## 

## 

## **5\. Conclusion**

### **Summary of Findings**

This research examined DoS, MITM, and Spoofing attacks—three fundamental threats that challenge modern cybersecurity.

* DoS attacks primarily target availability, preventing legitimate users from accessing services.

* MITM attacks compromise confidentiality, allowing attackers to intercept and manipulate data.

* Spoofing attacks undermine integrity and trust, deceiving users and systems into accepting forged identities.

Each threat exploits weaknesses in communication protocols or user awareness, but with proactive defense strategies, their impact can be significantly minimized.

### **Final Statement**

In an age where digital infrastructure supports nearly all aspects of human activity, maintaining network security is not optional—it is a necessity. Continuous monitoring, strong authentication, encryption, and user education form the foundation of a secure cyber environment. By understanding these threats, cybersecurity professionals can create resilient systems capable of withstanding evolving attacks.

## 

## 

## 

## 

## 

## 

## **6\. References**

1. Cloudflare. *What is a DDoS Attack?* Retrieved from [https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/)

2. Kaspersky. *Man-in-the-Middle Attacks Explained.* Retrieved from https://www.kaspersky.com/resource-center/definitions/man-in-the-middle-attack

3. Cisco. *Spoofing Attacks – Overview and Prevention.* Retrieved from https://www.cisco.com/c/en/us/products/security/what-is-spoofing.html

4. Dyn Case Study – *2016 Mirai Botnet Attack Report.*

5. WHO Cybersecurity Advisory – *Email Spoofing Incident, 2020\.*

6. OWASP Foundation. *Top 10 Network Security Risks.* Retrieved from [https://owasp.org/](https://owasp.org/)

[image1]: <data:image/png;base64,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>