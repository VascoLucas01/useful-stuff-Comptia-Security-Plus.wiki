## **1. A company is considering implementing a BYOD policy. What is the most significant security risk to consider?**

A. Increased hardware costs

B. Reduced network performance

C. Possible data leakage

D. Potential for decreased productivity

> **ANSWER:** C

## **2. A security analyst observes a huge amount of ICMP echo reply (ping) traffic coming from multiple sources to a single destination within the network. What type of attack is most likely occurring?**

A. Man-in-the-Middle attack

B. Smurf attack

C. Fraggle attack

D. Ping of Death attack

> **ANSWER:** B

> **JUSTIFICATION:**

> A. A man-in-the-middle attack is a where the attacker secretly relays and possibly alters the communications between two parties who believe that they are directly communicating with each other, as the attacker has inserted themselves between the two parties. [Wikipedia](https://en.wikipedia.org/wiki/Man-in-the-middle_attack)

> B. A Smurf attack is a type of network-based DDoS (Distributed Denial of Service) attack in which an attacker sends a large number of ICMP (Internet Control Message Protocol) echo request packets to a network's broadcast address using a spoofed source IP address. The network then responds by sending ICMP echo reply packets to the victim's IP address, overwhelming the victim's network and causing it to become unresponsive. By amplifying the attack through the broadcast address, the attacker can magnify the impact of their assault and potentially disrupt the targeted network's normal operations.

> C. A Fraggle attack is similar to a Smurf attack, but instead of using ICMP packets, it utilizes UDP (User Datagram Protocol) packets.

> D. A Ping of Death attack is a type of cyber attack that exploits vulnerabilities in the Internet Control Message Protocol (ICMP) protocol. In this attack, an attacker sends an oversized or malformed ICMP packet, typically a large ICMP echo request (ping) packet, to a target system. The packet is intentionally designed to exceed the maximum allowable size of 65,535 bytes. When the target system receives and tries to process this oversized packet, it can lead to buffer overflow or other memory-related issues, potentially causing the system to crash, become unstable, or even allow remote code execution. The Ping of Death attack exploits a weakness in the target system's ability to handle such large or malformed ICMP packets, leading to disruption or compromise of the targeted system.

## **3. Which protocol is vulnerable to sniffing attacks because it transmits usernames and passwords in cleartext?**

A. SSH

B. FTP

C. HTTPS

D. SNMP

> **ANSWER:** B

## **4. A company has a policy that requires all mobile devices to be encrypted. What is the primary purpose of this policy?**

A. To prevent data loss if a device is physically lost or stolen

B. To ensure the devices cannot be used for personal tasks

C. To prevent unauthorized access to the corporate Wi-Fi network

D. To ensure all software on the devices is up to date

> **ANSWER:** A

## **5. A cybersecurity analyst is reviewing a series of failed login attempts on the company's user portal. The attempts appear to be using common usernames and passwords. Which type of attack is most likely being attempted?**

A. DDoS attack

B. Phishing attack

C. Brute force attack

D. Watering hole attack

> **ANSWER:** C

## **6. Which of the following symmetric encryption algorithms is considered to be the most secure?**

A. DES

B. RC4

C. AES

D. 3DES

> **ANSWER:** C

## **7. What does a rootkit primarily target?**

A. Network traffic

B. User data

C. Operating system

D. Firewall rules

> **ANSWER:** C

## **8. A cybersecurity analyst has discovered that an attacker has been moving laterally within the network. What is the BEST next step?**

A. Implement a honeypot

B. Disconnect the entire network

C. Perform a risk assessment

D. Contain the compromise

> **ANSWER:** D

> **EXTRA NOTES**

> Incident Response Cycle:
> 1. Preparation
> 2. Identification
> 3. Containment
> 4. Eradication
> 5. Recovery
> 6. Lessons Learned