# TP01 – First network: client and server

| | |
|---|---|
| **Date** | 2026-__-__ |
| **Duration** | __ h |
| **Level** | 🟢 Beginner |
| **Tools & versions** | Cisco Packet Tracer 9.0.1 |
| **Skills** | IPv4 addressing, subnet mask, ping, client/server, troubleshooting |

> ⚠️ Lab environment (Packet Tracer). All names and addresses are fictitious.

## 1. Objective
<!-- 2–3 sentences in your own words: what did you build and why does it matter at work? -->

## 2. Context and theory
<!-- 5–10 lines in YOUR OWN WORDS: what is a client, a server, an IP address, a mask? Why no gateway here? -->

## 3. Network diagram
![Topology](diagrams/topology.png)

## 4. Addressing plan

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | FastEthernet0 → SW1 Fa0/1 | 192.168.1.10 | 255.255.255.0 | none |
| PC1 | FastEthernet0 → SW1 Fa0/2 | 192.168.1.11 | 255.255.255.0 | none |
| SRV0 | FastEthernet0 → SW1 Fa0/3 | 192.168.1.100 | 255.255.255.0 | none |

## 5. Predictions
<!-- Write what you expected BEFORE testing, e.g. "I expect 4 replies to the ping because…" -->
- I expect that ___ because ___.

## 6. Procedure
### 6.1 Build the topology
<!-- What you did, in 2–3 lines. -->

### 6.2 Configure static IP addresses
<!-- What you did. -->
![IP configuration of PC0](screenshots/01-ip-config-pc0.png)
![IP configuration of PC1](screenshots/05-ip-config-pc1.png)
![IP configuration of Server0](screenshots/06-ip-config-server0.png)

### 6.3 Test connectivity
![Pings from PC0 and ipconfig /all](screenshots/02-ping-ok.png)
![Ping from PC1 to the server](screenshots/07-ping-pc1-server.png)

### 6.4 Web service on the server
![HTTP service turned on](screenshots/08-http-service-on.png)
![Web page seen from a PC](screenshots/03-web-page.png)

## 7. Configuration files
- Packet Tracer file: [packet-tracer/TP01.pkt](packet-tracer/TP01.pkt)

## 8. Tests and results

| # | Test | Command | Expected | Obtained | OK? |
|---|---|---|---|---|---|
| 1 | PC0 → PC1 | `ping 192.168.1.11` | 4 replies | | |
| 2 | PC0 → SRV0 | `ping 192.168.1.100` | 4 replies | | |
| 3 | PC0 settings | `ipconfig /all` | IP, mask, MAC shown | | |
| 4 | Web page from a PC | Browser → `http://192.168.1.100` | Custom page | | |
| 5 | PC1 → SRV0 | `ping 192.168.1.100` | 4 replies | | |

## 9. Problems encountered and solutions (break/fix)

| Case | Symptom (what I saw) | Diagnosis | Root cause | Fix |
|---|---|---|---|---|
| 1. PC1 in 192.168.2.0/24 | | | | |
| 2. Mask mismatch (/16 vs /24) | | | | |
| 3. Duplicate IP | | | | |
| 4. Cross-over cable | | | | |

![Case 1: PC1 moved to 192.168.2.0/24](screenshots/04-break-network.png)
![Case 2: mask mismatch](screenshots/04-break-mask.png)

<!-- Also add any REAL problem you had (typo, wrong cable…): recruiters value this section most. -->

## 10. Security considerations
<!-- 2–3 lines: e.g. what would be risky with static IPs managed by hand in a real company? -->

## 11. Conclusion
- **What I learned:**
- **What I would improve:**
- **Next step:** TP02 – binary and hexadecimal.

## 12. Sources
- Course: Chapter 1 – Networks, clients and servers
