# TCP 3-Way Handshake Analysis

## Overview
This repository contains an analysis of the TCP 3-way handshake, captured using Wireshark.  
It demonstrates how a TCP connection is established reliably through SYN, SYN-ACK, and ACK packets.

---

## Repository Contents
- `capture.pcapng` — Raw Wireshark capture of the handshake.  
- `screenshots/` — Screenshots highlighting key packets:
  - `syn-ack.png` — SYN-ACK packet from server.  
  - `ack.png` — Final ACK packet from client.  
  - `TLS client hello packet.png` — Optional TLS handshake example (if captured).  

---

## Key Concepts Demonstrated
1. **SYN (Synchronize)** — Initiates a TCP connection from client to server.  
2. **SYN-ACK (Synchronize-Acknowledge)** — Server acknowledges client request and synchronizes its own sequence number.  
3. **ACK (Acknowledge)** — Client confirms the server’s SYN-ACK.  
4. **Reliable Connection** — This 3-step process prevents half-open connections and ensures both sides are ready to transmit data.  
5. **Sequence & Acknowledgment Numbers** — Shows how TCP tracks packet order and delivery.

---

## How to Use
1. Install Wireshark (https://www.wireshark.org/).  
2. Open `capture.pcapng` in Wireshark.  
3. Use filters like:

tcp.flags.syn == 1
tcp.flags.ack == 1

to isolate the handshake packets.  
4. Review screenshots for visual reference of the handshake sequence.

---

## Notes
- This capture was performed in a controlled environment for learning purposes.  
- Understanding this handshake is essential for analyzing TCP traffic, network troubleshooting, and cybersecurity exercises.

---

## License
This repository is for educational purposes and is released under the MIT License.
