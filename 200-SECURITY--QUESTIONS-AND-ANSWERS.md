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

> **Incident Response Cycle:**
> 1. Preparation
> 2. Identification
> 3. Containment
> 4. Eradication
> 5. Recovery
> 6. Lessons Learned

## **9. Which of the following is considered an example of a technical control?**

A. Security policy (operational control)

B. User training (operational control)

C. Firewall

D. Background checks (managment control)

> **ANSWER:** C

## **10. A company has implemented a system to centralize the management of user credentials. What is this system known as?**

A. Network Access Control (NAC)

B. Security Information and Event Management (SIEM)

C. Identity and Access Management (IAM)

D. Data Loss Prevention (DLP)

> **ANSWER:** C

## **11. What is the primary purpose of a Web Application Firewall (WAF)?**

A. Block malicious IP addresses

B. Protect against SQL injection and XSS attacks

C. Filter out spam emails

D. Provide VPN access for remote users

> **ANSWER:** B

> **EXTRA NOTES**

> **WAF (Web Application Firewall)**

> It helps protect web applications by filtering and monitoring HTTP traffic between a web application and the Internet. It typically protects web applications from attacks such as cross-site forgery, XSS, SQL injection, among others. A WAF is a protocol layer 7 defense, and is not designed to defend against all types of attacks. By deploying a WAF in front of a web application, a shield is placed between the web application and the Internet. While a proxy server protects a client machine's identity by using an intermediary, a WAF is a type of reverse-proxy, protecting the server from exposure by having clients pass through the WAF before reaching the server.

# **12. What is the main difference between a worm and a virus?**

A. A worm is always malicious, while a virus can be benign

B. A virus requires user action to spread, while a worm can spread by itself

C. A worm can be programmed, while a virus cannot

D. A virus targets the operating system, while a worm targets applications

> **ANSWER:** B

## **13. Which of the following is a type of public key infrastructure (PKI) attack where the attacker redirects the user to a malicious website that appears to be legitimate?**

A. Replay attack

B. Pharming attack

C. Session hijacking

D. Man-in-the-Middle attack

## **14. A system administrator finds a file on a user's desktop that appears to contain a list of passwords for various company systems. What type of attack has likely occurred?**

A. Password spraying

B. Credential harvesting

C. Rainbow table attack

D. Birthday attack

> **ANSWER:** C

> **JUSTIFICATION:**

> A. A password spraying is an attack that attempts commonly used passwords or a small set of passwords against multiple user accounts.

> B. A credential harvesting refers to the process of maliciously collecting sensitive login credentials

> C. A rainbow table attack is a method used to crack or reverse enginner hashed passwords by precomputing and storing a large table of possible password hash values and their corresponding plaintext passwords

> D. 

## **15. A company has implemented a system that uses a single secure private key to encrypt and decrypt messages. What type of encryption system is this?**

A. Asymmetric encryption

B. Symmetric encryption

C. Hash function

D. Digital signature

> **ANSWER:** B

## **16. A security analyst is examining logs and notices a large number of HTTP GET and POST requests from an IP address that doesn't belong to the company. What type of attack is likely occurring?**

A. DNS poisoning

B. ARP spoofing

C. SQL injection

D. Directory traversal

> **ANSWER:** C

> **JUSTIFICATION:**

> A. A DNS poisoning is a type of cyber attack that manipulates the Domain Name System (DNS) to redirect domain name resolution requests to malicious or unauthorized IP address

> B. ARP spoofing, ARP cache poisoning, or ARP poison routing, is a technique by which an attacker sends (spoofed) Address Resolution Protocol (ARP) messages onto a local area network. Generally, the aim is to associate the attacker's MAC address with the IP address of another host, such as the default gateway, causing any traffic meant for that IP address to be sent to the attacker instead.

> C. It is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database.

> D. Directory traversal (also known as file path traversal) is a web security vulnerability that allows an attacker to read arbitrary files on the server that is running an application.

## **17. A DDoS attack is overwhelming the company's website. Which of the following would be the most effective way to mitigate this attack?**

A. Install a more powerful server

B. Increase the bandwidth of the Internet connection

C. Implement rate limiting

D. Block all incoming traffic

> **ANSWER:** C

## **18. What is the primary purpose of a VLAN?**

A. To increase the speed of the network

B. To separate network traffic

C. To add additional devices to the network

D. To secure wireless connections

> **ANSWER:** B

## **19. Which of the following is a risk associated with cloud computing?**

A. Increased cost

B. Limited scalability

C. Vendor lock-in

D. Lack of control over physical security

> **ANSWER:** C

> **EXTRA NOTES**

> C. Vendor lock-in refers to a situation where the cost of switching to a different vendor is so high that the customer is essentially stuck with the original vendor. Because of financial pressures, an insufficient workforce, or the need to avoid interruptions to business operations, the customer is "locked in" to what may be an inferior product or service.

## **20. An employee receives an email that appears to be from the CEO asking for sensitive company information. What type of attack is this an example of?**

A. Phishing

B. Vishing

C. Whaling

D. Spear phishing

> **ANSWER:** C

## **21. Which form of authentication is based on something the user has?**

A. Password

B. Fingerprint

C. Security token

D. PIN

> **ANSWER:** C

## **22. Which of the following is the most critical step in responding to a security incident?**

A. Reporting the incident to law enforcement

B. Notifying customers of the incident

C. Documenting the incident

D. Identifying the root cause of the incident
 
> **ANSWER:** C

## **23. Which of the following is NOT a characteristic of a zero-day vulnerability?**

A. It is unknown to the software vendor

B. There is no patch available

C. It is often exploited by hackers

D. It is easy to detect

> **ANSWER:** D

## **24. Which technology is used to separate a physical server into multiple virtual servers?**

A. VPN

B. VLAN

C. Hypervisor

D. Proxy server

> **ANSWER:** C

## **25. Which of the following is a security advantage of using a virtual private network (VPN)?**

A. It increases network speed

B. It encrypts data in transit

C. It prevents DDoS attacks

D. It eliminates the need for firewalls

> **ANSWER:** B

## **26. A security analyst has detected an anomaly in network traffic. Which tool would be best suited to further investigate this issue?**

A. Network scanner

B. Protocol analyzer

C. Vulnerability scanner

D. Honeypot

> **ANSWER:** B

## **27. Which type of malware requires a host program to spread?**

A. Worm

B. Trojan

C. Rootkit

D. Ransomware

> **ANSWER:** B

## **28. What is the main benefit of a stateful firewall over a stateless firewall?**

A. It can block malicious IP addresses

B. It can filter traffic based on the state of the connection

C. It can prevent DDoS attacks

D. It can provide VPN access for remote users

> **ANSWER:** B

## **29. A company is considering outsourcing its email services to a cloud provider. What type of cloud service model is it considering?**

A. Infrastructure as a Service (IaaS)

B. Software as a Service (SaaS)

C. Platform as a Service (PaaS)

D. Security as a Service (SECaaS)

> **ANSWER:** B

## **30. Which type of security testing involves the tester having full knowledge of the system being tested?**

A. Black box testing

B. Gray box testing

C. White box testing

D. Red team testing

> **ANSWER:** C

## **31. A company has implemented a policy that requires all employees to use a smart card and a PIN to access the corporate network. What type of authentication method is this?

A. Biometric authentication

B. Single-factor authentication

C. Two-factor authentication

D. Multifactor authentication

> **ANSWER:** D