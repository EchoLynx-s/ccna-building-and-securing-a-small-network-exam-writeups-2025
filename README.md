# CCNA Practice Questions — Study Notes (Q1–Q35)

## Quick Navigation (Q1–Q35)
- [Q1](#q1)
- [Q2](#q2)
- [Q3](#q3)
- [Q4](#q4)
- [Q5](#q5)
- [Q6](#q6)
- [Q7](#q7)
- [Q8](#q8)
- [Q9](#q9)
- [Q10](#q10)
- [Q11](#q11)
- [Q12](#q12)
- [Q13](#q13)
- [Q14](#q14)
- [Q15](#q15)
- [Q16](#q16)
- [Q17](#q17)
- [Q18](#q18)
- [Q19](#q19)
- [Q20](#q20)
- [Q21](#q21)
- [Q22](#q22)
- [Q23](#q23)
- [Q24](#q24)
- [Q25](#q25)
- [Q26](#q26)
- [Q27](#q27)
- [Q28](#q28)
- [Q29](#q29)
- [Q30](#q30)
- [Q31](#q31)
- [Q32](#q32)
- [Q33](#q33)
- [Q34](#q34)
- [Q35](#q35)

---

<a id="q1"></a>
## Q1. Steps needed to configure a switch for SSH (order doesn’t matter)

**Prompt (items to classify):**
- Create a local user.
- Generate RSA keys.
- Configure a domain name.
- Use the `login local` command.
- Use the `transport input ssh` command.

**Answer (Required vs Not Required):**
- Create a local user. → **Required steps for SSH configuration**
- Generate RSA keys. → **Required steps for SSH configuration**
- Configure a domain name. → **Required steps for SSH configuration**
- Use the `login local` command. → **Required steps for SSH configuration**
- Use the `transport input ssh` command. → **Required steps for SSH configuration**

**Why (CCNA):**
- **SSH needs public-key crypto**, so the device must have **RSA keys** (`crypto key generate rsa`).  
- IOS won’t generate RSA keys unless the device has a **hostname + domain name** (domain name is explicitly listed here).  
- Remote access happens on **VTY lines**. If you want to authenticate against the local user database, you must set **`login local`** under `line vty ...`.  
- To enforce SSH (and prevent Telnet), set **`transport input ssh`** on the VTY lines.  
- A **local user** (`username ... secret ...`) provides the credentials SSH will use (unless you’re using AAA/RADIUS/TACACS+, which isn’t in this question).

---

<a id="q2"></a>
## Q2. Match the information security threat type to the scenario

**Categories:**
- disruption of service
- identity theft
- data loss
- information theft

**Options (scenarios):**
- pretending to be someone else by using stolen personal information to apply for a credit card
- obtaining trade secret documents illegally
- installing virus code to destroy surveillance recordings for certain days
- preventing users from accessing a website by sending a large number of link requests in a short period

**Answer:**
- **Disruption of service →** preventing users from accessing a website by sending a large number of requests (DoS)
- **Identity theft →** pretending to be someone else using stolen personal info (credit card application)
- **Data loss →** installing virus code to destroy surveillance recordings
- **Information theft →** obtaining trade secret documents illegally

**Why (CCNA):**
- **Disruption of service** attacks target **availability** (A in CIA triad). A flood of requests is classic **DoS** behavior.
- **Identity theft** is impersonation using stolen identity data (PII).
- **Data loss** is destruction/corruption/removal of data (surveillance recordings being destroyed).
- **Information theft** is unauthorized access/exfiltration of sensitive info (trade secrets).

---

<a id="q3"></a>
## Q3. What is the role of an IPS?

**Options:**
- A. authenticating and validating traffic  
- B. filtering of nefarious websites  
- C. connecting global threat information to Cisco network security devices  
- D. detecting and blocking of attacks in real time  

**Answer:** **D**

**Why (CCNA):**
- An **IPS (Intrusion Prevention System)** sits **inline** (or functionally inline) and can **detect malicious traffic and actively block/drop it** in real time.
- **IDS** detects/alerts; **IPS** detects **and prevents** (drops packets, resets sessions, shuns sources, etc.).
- Website filtering is usually **URL filtering**/proxy features, not IPS.
- Threat-intel connectivity is more like “security intelligence feeds” integration, not the core IPS role.

---

<a id="q4"></a>
## Q4. Advantage of using SSH over Telnet

**Options:**
- A. SSH is easier to use.  
- B. SSH operates faster than Telnet.  
- C. SSH provides secure communications to access hosts.  
- D. SSH supports authentication for a connection request.  

**Answer:** **C**

**Why (CCNA):**
- **Telnet is plaintext**: usernames/passwords and commands can be sniffed.
- **SSH encrypts the session** (confidentiality + integrity), protecting credentials and data in transit.
- Both can authenticate, but the differentiator is **encryption** and secure channel properties.

---

<a id="q5"></a>
## Q5. Security design approach being implemented

**Prompt (summary):** Multiple controls are deployed: application-aware firewall + IDS on ISP connection, second firewall to separate networks, and an IPS internally.

**Options:**
- A. attack based  
- B. layered  
- C. structured  
- D. risk based  

**Answer:** **B**

**Why (CCNA):**
- Using **multiple, overlapping security controls at different points** is **layered security** (aka **defense in depth**).
- If one control fails or is bypassed, another layer may still detect/stop the threat.
- “Risk-based” is about selecting controls based on assessed risk; the question emphasizes **multiple layers**.

---

<a id="q6"></a>
## Q6. Match the description to the type of firewall filtering

**Categories:**
- stateful packet inspection
- application filtering
- URL filtering
- packet filtering

**Options (descriptions):**
- prevents or allows access based on web addresses or keywords  
- prevents or allows access based on whether the traffic is in response to requests from internal hosts  
- prevents or allows access based on the port numbers used in the request  
- prevents or allows access based on the IP or MAC addresses of the source and destination  

**Answer:**
- **Stateful packet inspection →** traffic allowed/denied based on whether it’s a legitimate response to an internal request
- **Application filtering →** allowed/denied based on port numbers used in the request (simplified CCNA mapping)
- **URL filtering →** allowed/denied based on web addresses/keywords
- **Packet filtering →** allowed/denied based on source/destination IP or MAC addresses

**Why (CCNA):**
- **Stateful** firewalls track **connection state** (session table). That’s how they know if inbound traffic matches an established/related session.
- **URL filtering** is an application-layer feature targeting web access decisions via domains/URLs/keywords.
- **Packet filtering** (stateless) commonly uses header fields (addresses/protocols). In many CCNA questions, addresses are the “headline” trait.
- **Application filtering** in basic CCNA contexts is often introduced as filtering by **services/applications**, which are commonly identified by well-known **ports** (e.g., HTTP 80/443, SSH 22).

---

<a id="q7"></a>
## Q7. Firewall feature ensuring inbound packets are legitimate responses to internal requests

**Options:**
- A. Packet filtering  
- B. URL filtering  
- C. Application filtering  
- D. Stateful packet inspection  

**Answer:** **D**

**Why (CCNA):**
- This is exactly what **stateful inspection** does: it tracks sessions initiated from inside and allows **return traffic** that matches the state table, while blocking unexpected inbound flows.

---

<a id="q8"></a>
## Q8. Difference between a virus and a worm

**Options:**
- A. Viruses hide in legitimate programs but worms do not.  
- B. Viruses self-replicate but worms do not.  
- C. Worms require a host file but viruses do not.  
- D. Worms self-replicate but viruses do not.  

**Answer:** **D — Worms self-replicate but viruses do not.**

**Why (CCNA):**
A **worm** is malware that can **spread (propagate) automatically**—often across a network—by exploiting vulnerabilities or weak configurations. The important CCNA idea is **no user participation is required** for the worm to continue spreading.

A **virus** usually **attaches to a host file/program** and typically needs **user action** (executing the infected file) to run and spread.

Why option **D** best matches this question’s intent:
- NetAcad commonly simplifies the difference as: **worms self‑replicate/spread on their own**, while **viruses depend on a host + execution**.
- So “worms self‑replicate but viruses do not” is shorthand for: **worms propagate autonomously**, viruses don’t propagate autonomously.

If your quiz shows a different “correct” option, send a screenshot showing which option is marked correct, because the wording is simplified.

---

<a id="q9"></a>
## Q9. Purpose of the network security authentication function

**Options:**
- A. to provide challenge and response questions  
- B. to keep track of the actions of a user  
- C. to determine which resources a user can access  
- D. to require users to prove who they are  

**Answer:** **D**

**Why (CCNA):**
- **Authentication** answers: “Who are you?” (identity verification).
- **Authorization** answers: “What are you allowed to do?” (that matches option C).
- **Accounting** tracks actions (option B) — together these are AAA.

---

<a id="q10"></a>
## Q10. Attack type gathering information about a network to identify vulnerabilities

**Options:**
- A. Reconnaissance  
- B. Dictionary  
- C. Man-in-the-middle  
- D. DoS  

**Answer:** **A**

**Why (CCNA):**
- **Reconnaissance** is information gathering (scanning, enumeration, OSINT) to discover targets and weaknesses before exploitation.
- **Dictionary** relates to password guessing.
- **MITM** intercepts/changes traffic.
- **DoS** targets availability by overwhelming resources.

---

<a id="q11"></a>
## Q11. What feature of SSH makes it more secure than Telnet for device management?

**Options:**
- A. confidentiality with IPsec  
- B. stronger password requirement  
- C. random one-time port connection  
- D. login information and data encryption  

**Answer:** **D**

**Why (CCNA):**
- SSH creates an **encrypted management session**, protecting both **credentials** and **CLI traffic** from sniffing and tampering.
- IPsec is separate (Layer 3 VPN suite) and not required for SSH.
- Password complexity is policy-based; it’s not what fundamentally differentiates SSH from Telnet.
- SSH uses a well-known TCP port (22 by default), not random one-time ports.

---

<a id="q12"></a>
## Q12. Ping works by IP, but browsing by domain name fails — best troubleshooting tool?

**Options:**
- A. ipconfig  
- B. tracert  
- C. netstat  
- D. nslookup  

**Answer:** **D**

**Why (CCNA):**
- If IP connectivity works but **domain-name browsing fails**, the likely issue is **DNS resolution**.
- `nslookup` tests DNS lookups directly (queries a DNS server, shows resolved IPs or failures), helping pinpoint where name resolution breaks.

---

<a id="q13"></a>
## Q13. Command to allow log messages to be displayed on remote (Telnet/SSH) sessions

**Options:**
- A. debug all  
- B. logging synchronous  
- C. terminal monitor  
- D. show running-config  

**Answer:** **C**

**Why (CCNA):**
- `terminal monitor` enables sending syslog messages to the **current VTY session** (remote terminal).
- `logging synchronous` changes how messages are displayed so they don’t interrupt typing, but it doesn’t enable remote logging output by itself the same way.
- `debug all` is noisy and unrelated to enabling log display.
- `show running-config` only displays configuration.

---

<a id="q14"></a>
## Q14. High priority for real-time application traffic — which two network services? (Choose two)

**Options:**
- A. Voice  
- B. FTP  
- C. Instant messaging  
- D. SNMP  
- E. Video  

**Answer:** **A and E**

**Why (CCNA):**
- **Voice** and **video** are latency/jitter-sensitive and often require **QoS prioritization** (low delay, low jitter).
- **FTP** is throughput-sensitive but can tolerate delay; it uses TCP and can retransmit.
- **SNMP** is management traffic (small bursts).
- Instant messaging is typically not as strict as real-time voice/video in CCNA QoS contexts.

---

<a id="q15"></a>
## Q15. True statement about Cisco IOS ping indicators

**Options:**
- A. `'!'` indicates the ping was unsuccessful and the device may have issues finding a DNS server.  
- B. A combination of `'.'` and `'!'` indicates that a router along the path did not have a route and responded with an ICMP unreachable message.  
- C. `'*'` indicates that the ping was successful but the response time was longer than normal.  
- D. `'U'` may indicate that a router along the path did not contain a route to the destination address and that the ping was unsuccessful.  

**Answer:** **D**

**Why (CCNA):**
- `!` = **success** (ICMP echo reply received).
- `.` = **timeout** (no reply within timeout window).
- `U` = **destination unreachable** (often from a router: no route / network unreachable / host unreachable depending on code).
- `*` is typically used during interactive ping prompts (or waiting indicators), not “slow success.”

---

<a id="q16"></a>
## Q16. Accurate description of redundancy

**Options:**
- A. configuring a router with a complete MAC address database to ensure all frames can be forwarded to the correct destination  
- B. designing a network to use multiple virtual devices to ensure that all traffic uses the best path through the internetwork  
- C. designing a network to use multiple paths between switches to ensure there is no single point of failure  
- D. configuring a switch with proper security to ensure that all traffic forwarded through an interface is filtered  

**Answer:** **C**

**Why (CCNA):**
- **Redundancy** means having **backup paths/devices** so a single failure doesn’t bring the network down.
- Multiple physical paths between switches (often combined with STP/EtherChannel designs) reduce **single points of failure**.

---

<a id="q17"></a>
## Q17. Interpreting ping output with `UUUUU`

**Prompt (summary):** A switch pings `10.1.1.1` and receives `UUUUU` with 0% success.

**Options:**
- A. Connectivity to the remote device was successful.  
- B. The connection timed out while waiting for a reply from the remote device.  
- C. A router along the path did not have a route to the destination.  
- D. A ping packet is being blocked by a security device along the path.  

**Answer:** **C**

**Why (CCNA):**
- `U` indicates an **ICMP Destination Unreachable** message (unreachable).
- In CCNA troubleshooting questions, this most commonly points to **no route** (or otherwise unreachable network/host) somewhere along the path.
- Timeouts are typically shown with `.` rather than `U`.
- An ACL could also produce unreachable in some designs, but with the provided options, **no route/unreachable** is the best match.

---

<a id="q18"></a>
## Q18. Purpose of using a protocol analyzer to capture traffic where an upgrade is being considered

**Options:**
- A. to establish a baseline for security analysis after the network is upgraded  
- B. to document and analyze network traffic requirements on each network segment  
- C. to identify the source and destination of local network traffic  
- D. to capture the Internet connection bandwidth requirement  

**Answer:** **B**

**Why (CCNA):**
- Before an upgrade, you capture traffic to create a **baseline** of **utilization, protocols, conversations, and throughput** per segment.
- This helps you size links, choose device capacity, and plan QoS or segmentation.
- The other options are narrower or mis-timed (e.g., “after upgraded”).

---

<a id="q19"></a>
## Q19. Network service that automatically assigns IP addresses

**Options:**
- A. DNS  
- B. Traceroute  
- C. Telnet  
- D. DHCP  

**Answer:** **D**

**Why (CCNA):**
- **DHCP** dynamically leases IP configuration (IP address, subnet mask, gateway, DNS, etc.).
- DNS resolves names ↔ IPs.
- Traceroute is a diagnostic.
- Telnet is a remote login protocol.

---

<a id="q20"></a>
## Q20. Method to send a ping specifying the source address for the ping

**Options:**
- A. Issue the ping command without specifying a destination IP address.  
- B. Issue the ping command after shutting down un-needed interfaces.  
- C. Issue the ping command from within interface configuration mode.  
- D. Issue the ping command without extended commands.  

**Answer:** **A**

**Why (CCNA):**
- On Cisco IOS, if you type **`ping`** (without a destination), IOS launches an **interactive/extended ping dialog** where you can specify parameters like **source address/interface**, repeat count, packet size, etc.
- “Without extended commands” is the opposite of what you need.
- Interface config mode is not where ping is normally launched in this way.
- Shutting down interfaces doesn’t help you specify a source; extended ping does.

---

<a id="q21"></a>
## Q21. Baseline RTT vs current RTT — what does it indicate?

**Prompt (summary):**
- Baseline RTT stats between H1 and H3: **36/97/132**
- Today RTT stats: **1458/2390/6066**

**Options:**
- A. Connectivity between H1 and H3 is fine.  
- B. H3 is not connected properly to the network.  
- C. Something is causing interference between H1 and R1.  
- D. Something is causing a time delay between the networks.  
- E. Performance between the networks is within expected parameters.  

**Answer:** **D**

**Why (CCNA):**
- The ping RTT values increased from tens/hundreds of ms to **thousands of ms**, indicating severe **latency**.
- Because RTT statistics are reported (not just timeouts), there is still *some* connectivity, but performance has degraded drastically.
- This points to congestion, routing issues, link problems, duplex mismatch, overloaded devices, or QoS/queueing problems—**a time delay between networks**, not a simple disconnected host.

---

<a id="q22"></a>
## Q22. Pings to other hosts fail and ping to default gateway also fails — what can be determined for sure?

**Options:**
- A. Nothing can be determined for sure at this point.  
- B. The TCP/IP protocol is not enabled.  
- C. The router that is attached to the same network as the workstation is down.  
- D. The NIC in the PC is bad.  

**Answer:** **A**

**Why (CCNA):**
- A failed ping to the default gateway could be caused by **many** issues:
  - wrong IP/subnet mask/default gateway on the PC
  - link down / unplugged cable / bad switch port
  - VLAN misconfiguration
  - gateway interface down
  - ACL/ICMP filtering
  - NIC problems
- With only these two ping tests, you **cannot** prove which specific component is at fault. More testing is needed (link lights, `ipconfig`, ARP table, switchport status, etc.).

---

<a id="q23"></a>
## Q23. Find IP address info, host name, and IOS version of neighboring Cisco devices

**Options:**
- A. show version  
- B. show cdp neighbors detail  
- C. show interfaces  
- D. show ip route  

**Answer:** **B**

**Why (CCNA):**
- **CDP** is Cisco’s Layer 2 neighbor discovery protocol.
- `show cdp neighbors detail` provides **neighbor hostname/device ID**, **management IP address**, platform, capabilities, and software details (including IOS info).
- `show version` shows only the *local* device.
- `show ip route` shows routing table, not neighbor identity details.

---

<a id="q24"></a>
## Q24. Windows PC shows IP address 169.254.10.3 — which two conclusions? (Choose two)

**Options:**
- A. The DNS server address is misconfigured.  
- B. The enterprise network is misconfigured for dynamic routing.  
- C. The default gateway address is not configured.  
- D. The PC is configured to obtain an IP address automatically.  
- E. The PC cannot contact a DHCP server.  

**Answer:** **D and E**

**Why (CCNA):**
- `169.254.0.0/16` is an **APIPA** address range used by Windows when it is set to **DHCP** but **cannot reach a DHCP server**.
- Therefore we can conclude:
  - the PC is set to **obtain IP automatically** (DHCP) ✅
  - the PC **cannot contact DHCP** ✅
- While APIPA often implies there’s no default gateway learned, the most direct and testable CCNA conclusions are the DHCP-related ones.

---

<a id="q25"></a>
## Q25. Ping fails between directly connected routers; why issue `show cdp neighbors`?

**Options:**
- A. determine if connectivity can be established from a non-directly connected network  
- B. suspects a virus because the ping command did not work  
- C. verify Layer 2 connectivity  
- D. verify the IP address configured on router R2  

**Answer:** **C**

**Why (CCNA):**
- **CDP works at Layer 2** and can confirm whether the devices see each other on the directly connected link.
- If ping fails, verifying **L2 adjacency** helps isolate the failure:
  - If CDP neighbors are present, the link is likely up at L2 (cabling/port up, correct encapsulation, etc.).
  - If CDP neighbors are absent, you may have a physical/L2 issue (shutdown interface, wrong cable, VLAN/encap issues, etc.).
- Note: `show cdp neighbors detail` would be more directly tied to verifying the neighbor IP, but the question’s command is specifically `show cdp neighbors`.

---

<a id="q26"></a>
## Q26. Prove communication exists from R2’s interface that H3 uses (H3 ↔ H1 issue)

**Options:**
- A. show cdp neighbors  
- B. traceroute  
- C. telnet  
- D. an extended ping  

**Answer:** **D**

**Why (CCNA):**
- The key phrase is “from the interface on R2 which H3 uses” → you must control the **source** of the test.
- An **extended ping** lets you specify the **source interface/address** on R2 to mimic traffic as if it originated from H3’s gateway-side interface.
- This proves whether routing/connectivity from that exact source path works, helping isolate whether the issue is H3 itself vs R2 configuration.

---

<a id="q27"></a>
## Q27. What info can be verified using `show version`?

**Options:**
- A. operational status of serial interfaces  
- B. administrative distance used to reach networks  
- C. value of the configuration register  
- D. routing protocol version that is enabled  

**Answer:** **C**

**Why (CCNA):**
- `show version` includes:
  - IOS/software version
  - uptime, reload reason
  - hardware details (CPU/memory)
  - and the **configuration register** value (e.g., `0x2102`).
- Interface operational status is more `show interfaces`.
- Administrative distance and routing protocol versions are routing-table/routing-protocol outputs (`show ip route`, `show ip protocols`).

---

<a id="q28"></a>
## Q28. Statement describing ping and tracert commands

**Options:**
- A. Both ping and tracert can show results in a graphical display.  
- B. Tracert uses IP addresses; ping does not.  
- C. Tracert shows each hop, while ping shows a destination reply only.  
- D. Ping shows whether the transmission is successful; tracert does not.  

**Answer:** **C**

**Why (CCNA):**
- **Ping** tests reachability (ICMP echo) to a **destination** and reports success/RTT (no hop-by-hop path).
- **Traceroute/tracert** discovers the **path** by leveraging TTL expiration, showing **each hop** along the route.

---

<a id="q29"></a>
## Q29. SSH configuration actions still needed after `login local` + `transport input ssh` (Choose three)

**Options:**
- A. Configure the correct IP domain name.  
- B. Create a valid local username and password database.  
- C. Set the user privilege levels.  
- D. Manually enable SSH after the RSA keys are generated.  
- E. Configure role-based CLI access.  
- F. Generate the asymmetric RSA keys.  

**Answer:** **A, B, and F**

**Why (CCNA):**
To complete basic SSH with local authentication:
- **Local user database (B)** provides credentials used by `login local`.
- **Domain name (A)** is required so IOS can generate RSA keys (used by SSH).
- **RSA keys (F)** are required for the SSH server process (public/private key pair).

Not required for completion in this context:
- **Privilege levels (C)** are optional (you can still SSH without customizing them).
- SSH does not need to be “manually enabled” after keys; once keys exist and VTY lines permit SSH, it works (D).
- **Role-based CLI** (E) is advanced access control, not required for SSH basic setup.

---

<a id="q30"></a>
## Q30. Exec timeouts improve security on which two ports? (Choose two)

**Options:**
- A. fast Ethernet interfaces  
- B. vty ports  
- C. console ports  
- D. loopback interfaces  
- E. serial interfaces  

**Answer:** **B and C**

**Why (CCNA):**
- `exec-timeout` is configured under **line configuration**:
  - `line console 0`
  - `line vty 0 4` (or similar)
- It automatically logs out idle sessions, reducing risk of someone hijacking an unattended management session.
- It does **not** apply to physical data interfaces like FastEthernet/Serial or virtual interfaces like Loopbacks.

---

<a id="q31"></a>
## Q31. Most effective way to mitigate a worm attack

**Options:**
- A. Download security updates from the operating system vendor and patch all vulnerable systems.  
- B. Ensure that all systems have the most current virus definitions.  
- C. Change system passwords every 30 days.  
- D. Ensure that AAA is configured in the network.  

**Answer:** **A**

**Why (CCNA):**
- Worms often spread by exploiting **unpatched vulnerabilities**. The strongest mitigation is **patch management** (remove the exploit path).
- Antivirus helps, but worms can spread faster than signatures update.
- Password rotation and AAA are important controls but don’t directly stop worm propagation exploits.

---

<a id="q32"></a>
## Q32. PT Activity — command required to complete SSH configuration

**Prompt:** “Open the PT Activity… Which command has to be configured on the router to complete the SSH configuration?”

**Options:**
- A. `enable secret class`  
- B. `ip domain-name cisco.com`  
- C. `service password-encryption`  
- D. `transport input ssh`  

**Answer:** **D — `transport input ssh`**

**Why (CCNA):**
In IOS, SSH access is controlled on the **VTY lines**. To complete SSH access in Packet Tracer, you typically must allow SSH as the inbound protocol:

- `line vty 0 4`
- `transport input ssh`

Why the other options are not “the missing SSH command” in this PT activity:
- `enable secret class` → secures privileged EXEC access, but **doesn’t enable SSH** by itself.
- `service password-encryption` → obscures (weakly encrypts) passwords in the config, but **doesn’t enable SSH**.
- `ip domain-name cisco.com` → often required **only if RSA keys still need to be generated**.  
  In the PT explanation, a domain name was already configured (`ip domain-name span.com`), so `ip domain-name cisco.com` is not the missing step.

So the best answer for this activity is **D**.

---

<a id="q33"></a>
## Q33. Best protocol to securely access network devices (including off-site buildings)

**Options:**
- A. HTTP  
- B. SSH  
- C. FTP  
- D. Telnet  

**Answer:** **B**

**Why (CCNA):**
- For secure remote CLI management, **SSH** is the standard because it encrypts authentication and session traffic.
- HTTP/FTP are not secure by default (unless HTTPS/SFTP are used, which aren’t options here).
- Telnet is plaintext.

---

<a id="q34"></a>
## Q34. Password “Feb121978” — which statement applies?

**Options:**
- A. It is strong because it uses a minimum of 10 numbers, letters and special characters.  
- B. It is weak since it is a word that is easily found in the dictionary.  
- C. It is strong because it uses a passphrase.  
- D. It is weak because it uses easily found personal information.  

**Answer:** **D**

**Why (CCNA):**
- “Feb121978” looks like a **date** (commonly a birthday or meaningful personal date).
- Passwords based on personal info are vulnerable to **guessing, OSINT, and targeted attacks**.
- Strong passwords are long, random/unpredictable, or passphrases that aren’t tied to personal data.

---

<a id="q35"></a>
## Q35. Verify IPv6 routing has been enabled — best command

**Options:**
- A. copy running-config startup-config  
- B. show interfaces  
- C. show running-config  
- D. show ip nat translations  

**Answer:** **C**

**Why (CCNA):**
- To verify IPv6 routing on a router, you typically look for **`ipv6 unicast-routing`** in the configuration.
- `show running-config` is the correct place to confirm that global command.
- NAT translations are IPv4 NAT-related (and not relevant here).
- “copy run start” saves config; it doesn’t verify IPv6 routing state.

---

---

## NetAcad study map for these 35 questions

> This section tells you *exactly where to review the concept* inside the Cisco NetAcad **CCNA: Introduction to Networks (ITN)** outline.
> NetAcad lesson numbering can vary slightly by cohort/version, so use the **topic titles** (they match the course pages).

### Module 2 — Basic Switch and End Device Configuration — Related questions: Q1, Q11, Q13, Q23, Q25, Q27, Q29, Q30, Q32, Q33
- Secure remote access (**SSH vs Telnet**) + SSH setup steps (domain name, RSA keys, local user, VTY `login local`, `transport input ssh`)  
  ↳ *Used in:* Q1, Q11, Q29, Q32, Q33
- Remote session logging behavior (`terminal monitor`, `logging synchronous`)  
  ↳ *Used in:* Q13
- CDP neighbor discovery (`show cdp neighbors detail`)  
  ↳ *Used in:* Q23, Q25
- Verify device information (`show version`, config register)  
  ↳ *Used in:* Q27
- Line security hardening (`exec-timeout` on console/VTY)  
  ↳ *Used in:* Q30

### Module 11 — IPv4 Addressing — Related questions: Q12, Q15, Q17, Q19, Q21, Q22, Q24
- DNS name resolution troubleshooting (`nslookup`)  
  ↳ *Used in:* Q12
- Interpreting ping results (success vs timeout vs unreachable)  
  ↳ *Used in:* Q15, Q17, Q22
- DHCP purpose (automatic IP assignment)  
  ↳ *Used in:* Q19
- APIPA / 169.254.0.0/16 (host couldn’t contact a DHCP server)  
  ↳ *Used in:* Q24
- Network baseline + performance symptoms (RTT jumps indicate delay/congestion)  
  ↳ *Used in:* Q21

### Module 13 — ICMP — Related questions: Q15, Q17, Q20, Q21, Q22, Q26, Q28
- ICMP echo indicators (`!`, `.`, `U`) and what they imply  
  ↳ *Used in:* Q15, Q17, Q22
- Extended ping (specifying a source interface/address)  
  ↳ *Used in:* Q20, Q26
- Traceroute/tracert purpose vs ping (hop-by-hop path vs end-to-end reachability)  
  ↳ *Used in:* Q28
- Latency/jitter interpretation (baseline vs current)  
  ↳ *Used in:* Q21

### Module 16 — Network Security Fundamentals — Related questions: Q2, Q3, Q4, Q5, Q6, Q7, Q8, Q9, Q10, Q31, Q34
- Threat categories (DoS/disruption, identity theft, information theft, data loss)  
  ↳ *Used in:* Q2
- IDS vs IPS (detect vs detect+block)  
  ↳ *Used in:* Q3
- Why SSH is safer than Telnet (encryption for credentials + session data)  
  ↳ *Used in:* Q4, Q11
- Defense in depth / layered security  
  ↳ *Used in:* Q5
- Firewall filtering types (packet, stateful, URL, application)  
  ↳ *Used in:* Q6, Q7
- AAA (Authentication vs Authorization vs Accounting)  
  ↳ *Used in:* Q9
- Reconnaissance  
  ↳ *Used in:* Q10
- Malware types (virus vs worm) + worm mitigation (patching)  
  ↳ *Used in:* Q8, Q31
- Password best practices  
  ↳ *Used in:* Q34

### Module 17 — Build a Small Network — Related questions: Q14, Q16, Q18, Q35
- Real‑time applications (voice/video) + QoS awareness  
  ↳ *Used in:* Q14, Q35
- Redundancy (multiple paths, remove single points of failure)  
  ↳ *Used in:* Q16
- Protocol analyzers for upgrade planning (traffic requirements per segment)  
  ↳ *Used in:* Q18
