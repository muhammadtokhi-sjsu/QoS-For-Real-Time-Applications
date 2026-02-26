# Quality of Service (QoS) for Real-Time Applications

**Graduate Computer Networks Design Project — CMPE 206**  
San José State University  
Author: **Muhammad Jamil Tokhi**

---

## Project Overview

Modern networks carry mixed traffic — web browsing, file transfers, video streaming, and real-time voice communication — over the same infrastructure. Without traffic prioritization, delay-sensitive applications such as Voice over IP (VoIP) can experience severe performance degradation.

This project demonstrates how **Quality of Service (QoS)** mechanisms improve performance for real-time applications under network congestion.

The experiment compares:

- **Best-Effort Networking (FIFO)**
- **Low Latency Queuing (LLQ)**

using a simulated enterprise network built in **GNS3**.

---

## Objective

Show how QoS policies affect traffic prioritization and improve reliability for real-time applications.

Goals:

- Build a multi-router topology
- Generate mixed traffic types
- Apply QoS policies at a network bottleneck
- Measure performance differences with and without QoS

---

## Background

### What is Quality of Service (QoS)?

QoS refers to mechanisms that control how network traffic is:

- prioritized
- delayed
- scheduled
- or dropped

QoS ensures critical applications maintain acceptable performance even during congestion.

---

### Why QoS is Necessary

Real-time applications require:

- Low latency
- Low jitter
- Minimal packet loss

Without QoS, TCP traffic can dominate bandwidth and starve real-time UDP traffic such as VoIP.

---

### QoS Architectures

#### Integrated Services (IntServ)
- Resource reservation per flow

#### Differentiated Services (DiffServ)
- Per-hop behavior classification
- Scalable traffic prioritization

QoS classification may use IP header fields such as:

- Priority field
- Differentiated Services field (DSCP)
- Extension headers

---

### QoS Queueing Mechanisms

| Method | Description |
|---|---|
| FIFO | First-In-First-Out, best effort networking |
| PQ | Priority queues based on traffic class |
| LLQ | Priority queue with bandwidth guarantees |
| WFQ | Weighted bandwidth sharing between flows |

This project focuses on **FIFO vs LLQ** comparison.

---

## Network Topology
![Network Topology](topology/gns3_topology.png)

The simulated topology contains multiple routers and hosts generating mixed traffic.

**Key Feature**

A **56 Kbps bottleneck link** between routers **R2 → R3** simulates congestion.

Network built using:

- GNS3 network emulator

Topology includes:

- VoIP server/client
- HTTP data server/client
- Multiple routed subnets


---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| GNS3 | Network simulation |
| Wireshark | Traffic capture & analysis |
| iperf3 | TCP traffic generation |
| SIPp | VoIP RTP traffic simulation |
| Cisco IOS QoS Policies | Traffic prioritization |

---

## Traffic Generation

### VoIP Traffic (UDP / RTP)

Simulated using SIPp.

VoIP Server:

    sipp -sn uac_pcap -i 192.168.56.25 -p 5060 \
    -mi 192.168.56.25 -mp 5000 192.168.2.2:5060 \
    -trace_msg -trace_err -r 1 -rp 5000 -l 2

VoIP Client:

    sipp -sn uas -rtp_echo -i 192.168.2.2 -p 5060 \
    -mi 192.168.2.2 -mp 4000 -trace_msg -trace_err

---

### HTTP Traffic (TCP)

Simulated using iperf3.

DATA-Server:

    iperf3 -s -p 80

DATA-Client:

    iperf3 -c 192.168.2.3 -p 80 -t 60

---

## Experiment Design

Two scenarios were tested.

### Scenario 1 — No QoS (FIFO)

- Default best-effort routing
- No traffic prioritization
- TCP and VoIP compete equally

Observed Behavior:

- VoIP traffic stopped transmitting during congestion
- TCP dominated bandwidth
- Real-time performance failed
---

### Scenario 2 — QoS Enabled (LLQ)

QoS applied on bottleneck interface.

---

## QoS Configuration

### 1. Classify RTP Traffic

    ip access-list extended SIPPRTP
     permit udp any any eq 5000
     permit udp any any eq 5002

    class-map match-any RTP
     match access-group name SIPPRTP

---

### 2. Parent Policy — Shape Link

    policy-map PARENT-56K
     class class-default
      shape average 56000
      service-policy CHILD-LLQ

---

### 3. Child Policy — Low Latency Queue

    policy-map CHILD-LLQ
     class RTP
      priority 32
     class class-default
      fair-queue

---

### 4. Apply Policy

    interface FastEthernet2/0
     service-policy output PARENT-56K

---

## Results

### Without QoS
- VoIP packets halted during congestion
- High jitter and packet loss
- Unacceptable real-time performance
![WireShark Capture1](results/fifo_capture.png)

### With LLQ QoS
- VoIP maintained continuous transmission
- Guaranteed **32 Kbps** bandwidth
- Stable real-time communication
![WireShark Capture2](results/llq_capture.png)

---

## Analysis

The experiment demonstrates:

- QoS prevents real-time traffic starvation
- Bandwidth guarantees improve consistency
- Converged networks require traffic classification

Even under identical traffic load:

- FIFO scheduling allowed TCP to monopolize bandwidth
- LLQ ensured predictable VoIP performance

---

## Key Takeaways

- Best-effort networking is insufficient for real-time services.
- QoS transforms shared networks into service-aware infrastructures.
- LLQ provides guarantees while preventing starvation of other traffic.
- QoS is essential for enterprise VoIP, video conferencing, and cloud systems.

---

## Repository Structure

    qos-real-time-applications/
    │
    ├── README.md
    ├── topology/
    │   └── gns3_topology.png
    │
    ├── configs/
    │   ├── R1.cfg
    │   ├── R2.cfg
    │   └── R3.cfg
    │
    ├── traffic/
    │   ├── sipp_commands.txt
    │   └── iperf_commands.txt
    │
    ├── results/
    │   ├── fifo_capture.png
    │   └── llq_capture.png
    │
    └── report/
        └── final_report.pdf

---

## Skills Demonstrated

- Network Design & Simulation
- Cisco QoS Configuration
- Traffic Engineering
- Performance Measurement
- Packet Analysis
- Real-Time Systems Networking

---

## References

- [1]  Ardagna, D., Casale, G., Ciavotta, M. et al. Quality-of-service in cloud computing: modeling techniques and their applications. J Internet Serv Appl 5, 11 (2014).  https://doi.org/10.1186/s13174-014-0011-3 
- [2] Attar H, Khosravi MR, Igorovich SS, Georgievan KN, Alhihi M. Review and performance  evaluation of FIFO, PQ, CQ, FQ, and WFQ algorithms in multimedia wireless sensor  networks.International Journal of Distributed Sensor Networks. 2020;16(6).  doi:10.1177/1550147720913233 https://journals.sagepub.com/doi/full/10.1177/1550147720913233 
- [3] Braden, R., Clark, D., and S. Shenker, "Integrated Services in the Internet Architecture: an  Overview", RFC 1633, DOI 10.17487/RFC1633, June 1994.  https://www.rfc-editor.org/info/rfc1633. 
- [4] Issac, B., Hamid, K. & Tan, C.E (2006, June). QoS Survey in IPv6 and Queuing Methods.  ICOCI, Kuala Lumpur, Malaysia, ISBN 1-4244-0219-0, pp.1-6.  https://arxiv.org/abs/1410.4695 
- [5] Varghese, George and Shreedhar, M., "Efficient Fair Queueing using Deficit Round Robin"  Report Number: WUCS-94-17 (1994). All Computer Science and Engineering Research. https://openscholarship.wustl.edu/cse_research/339 

---

## Author

**Muhammad Jamil Tokhi**  
M.S. Computer Engineering — San José State University

---