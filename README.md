# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info
<img width="1237" height="1097" alt="Screenshot 2026-12-03 014520" src="https://github.com/user-attachments/assets/b07e5609-292d-453f-9774-e99f0571f481" />
<img width="1235" height="1136" alt="Screenshot 2026-12-03 014535" src="https://github.com/user-attachments/assets/8ebe4633-5017-435f-ae40-227c466eae7c" />
<img width="1231" height="1111" alt="Screenshot 2026-12-03 014546" src="https://github.com/user-attachments/assets/a715a3fa-551b-4aeb-ada4-198891accea6" />
<img width="1220" height="1126" alt="Screenshot 2026-12-03 014600" src="https://github.com/user-attachments/assets/639f10a3-5a76-449b-9f87-2f6705f82ec3" />
<img width="1231" height="1128" alt="Screenshot 2026-12-03 014616" src="https://github.com/user-attachments/assets/24a5aeba-e8e1-4fc0-925a-d860bd6de942" />
<img width="1207" height="1091" alt="Screenshot 2026-12-03 014647" src="https://github.com/user-attachments/assets/2c4329ec-49e3-4fb7-b59c-e3da246a0ab5" />
<img width="1235" height="1127" alt="Screenshot 2026-12-03 014716" src="https://github.com/user-attachments/assets/b03273ff-10dc-4277-9b1f-1c0b4c3583b8" />
<img width="1237" height="1126" alt="Screenshot 2026-12-03 014814" src="https://github.com/user-attachments/assets/09f08503-16fe-47ae-9153-5553a89cac1a" />

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
