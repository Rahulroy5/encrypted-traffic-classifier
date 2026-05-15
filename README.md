# Encrypted Traffic Classifier

## What this project is
Build an ML model that takes a network packet capture (`.pcap` file) and classifies the traffic into categories like **Tor / VPN / regular HTTPS / video streaming / etc.** — without decrypting anything.

This is the same kind of tool a censor uses to detect VPNs, but built here for **research and learning**: understanding *what is detectable* in encrypted traffic, so we know how strong (or weak) circumvention tools really are.

## What I want to do
1. Learn networking from scratch — packets, TCP/IP, ports, protocols.
2. Learn to read `.pcap` files with **Wireshark** and **tcpdump**.
3. Use the public **ISCXVPN2016** and **ISCXTor2016** datasets.
4. Extract features from packet flows (timing, sizes, direction, volume) using **CICFlowMeter**.
5. Train a baseline classifier (Random Forest / XGBoost).
6. Extend to a deep learning model (1D-CNN on raw packet bytes).
7. Compare results, write up findings.

## Tech stack
- **Language:** Python
- **Networking tools:** Wireshark, tcpdump, CICFlowMeter, Scapy
- **ML:** scikit-learn (Random Forest, XGBoost), PyTorch (1D-CNN)
- **Data:** pandas, NumPy
- **Notebook:** Jupyter

### Suggested tags (for GitHub / portfolio)
`machine-learning` `network-security` `traffic-classification` `encrypted-traffic` `deep-learning` `pcap` `wireshark` `vpn-detection` `tor` `cybersecurity` `1d-cnn` `random-forest`

---

## Suggested order to work through this
1. Cloudflare + Julia Evans posts → get the vocabulary.
2. Wireshark User Guide + one Malware-Traffic-Analysis exercise → touch a real pcap.
3. Run CICFlowMeter on a small ISCXVPN2016 pcap to produce a CSV → bridges networking → ML.
4. Train a Random Forest on those features (sklearn).
5. Read the Draper-Gil paper to understand *why* the features work.
6. Then try the 1D-CNN approach.

---

## Resources — Blogs & Articles

> Note: links were compiled from well-known canonical sources but not freshly verified in this session. If any link is dead, search the title.

### Networking fundamentals (zero background)
- **Cloudflare Learning Center — What is a packet? / What is TCP/IP?** — plain-English explainers on packets, TCP vs UDP, OSI model. https://www.cloudflare.com/learning/network-layer/what-is-a-packet/
- **Julia Evans — Networking posts & zines** — friendly, hand-drawn explanations of TCP, DNS, tcpdump. https://jvns.ca/categories/networking/
- **Ben Eater — Networking notes** — first-principles walkthrough of bytes moving on a wire through IP/TCP. https://eater.net/inet
- **Beej's Guide to Network Programming** — free book; chapters 1–3 give a clean low-level mental model. https://beej.us/guide/bgnet/

### Packet analysis / Wireshark
- **Wireshark Official User Guide** — authoritative, free. https://www.wireshark.org/docs/wsug_html_chunked/
- **Malware-Traffic-Analysis.net — Exercises** — real pcaps with step-by-step writeups. https://www.malware-traffic-analysis.net/training-exercises.html
- **Chris Sanders — Packet Analysis articles** — capture filters, display filters, protocol dissection. https://chrissanders.org/category/packet-analysis/
- **HackTricks — Pcap Inspection** — cheatsheet of tools (tshark, tcpdump, Zeek, Scapy). https://book.hacktricks.xyz/generic-methodologies-and-resources/pentesting-network/pcap-inspection

### Encrypted traffic classification (papers + tools)
- **Draper-Gil et al., "Characterization of Encrypted and VPN Traffic using Time-related Features"** — the original ISCXVPN2016 paper, defines the flow-timing features. https://www.scitepress.org/Papers/2016/57407/57407.pdf
- **Lashkari et al., "Characterization of Tor Traffic using Time-based Features"** — ISCXTor2016 paper. https://www.scitepress.org/Papers/2017/61105/61105.pdf
- **CICFlowMeter (GitHub)** — extracts flow features from pcaps into ML-ready CSVs. https://github.com/ahlashkari/CICFlowMeter
- **Aceto et al., "Mobile Encrypted Traffic Classification Using Deep Learning"** — readable intro to 1D-CNN approaches. https://arxiv.org/abs/1812.10417
- **Wang et al., "End-to-end Encrypted Traffic Classification with 1D-CNN"** — reference paper for raw-bytes 1D-CNN. https://ieeexplore.ieee.org/document/8004872

### Datasets
- **ISCXVPN2016** — pcaps + labeled flow CSVs (VPN vs non-VPN). https://www.unb.ca/cic/datasets/vpn.html
- **ISCXTor2016** — Tor vs non-Tor. https://www.unb.ca/cic/datasets/tor.html
- **CIC-Darknet2020** — merged Tor + VPN benchmark. https://www.unb.ca/cic/datasets/darknet2020.html
- **MAWI Traffic Archive** — real-world backbone pcaps (unlabeled). https://mawi.wide.ad.jp/mawi/
- **Stratosphere IPS datasets** — labeled pcaps incl. encrypted C2 traffic. https://www.stratosphereips.org/datasets-overview

---

## Resources — YouTube

### Networking fundamentals
- **Practical Networking — Networking Fundamentals (Playlist)** — IP, subnetting, TCP/UDP, ports, NAT. Best beginner playlist. https://www.youtube.com/playlist?list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi
- **Professor Messer — Network+ N10-008 Course** — full free cert course; covers OSI, TCP/IP, ports. https://www.youtube.com/playlist?list=PLG49S3nxzAnl_tQe3kvnmeMid0mjF8Le8
- **freeCodeCamp — Computer Networking Course** — single ~10-hour structured intro. https://www.youtube.com/watch?v=qiQR5rTSshw
- **PowerCert — OSI Model Explained** — short animated 7-layer mental model. https://www.youtube.com/watch?v=vv4y_uOneC0

### Wireshark / packet analysis
- **Chris Greer's channel** — de-facto Wireshark teacher on YouTube. Start with his TCP/IP Fundamentals series. https://www.youtube.com/@ChrisGreer
- **David Bombal — Wireshark Masterclass** — beginner-friendly with lots of hands-on captures. https://www.youtube.com/@davidbombal
- **HackerSploit — Wireshark Tutorial for Beginners** — security-flavored intro. https://www.youtube.com/watch?v=TkCSr30UojM
- **SharkFest talks** (official Wireshark conference) — search "SharkFest Wireshark" on YouTube for advanced pcap analysis.

### ML on network traffic
*(Thin on YouTube — most quality content lives in papers. The best available:)*
- **USENIX channel** — search "encrypted traffic classification" for academic talks on FlowPic, Deep Packet, ET-BERT. https://www.youtube.com/@USENIXAssociation
- **Hussein Nasser** — TCP/TLS/QUIC internals; essential context for what features even *exist* in encrypted flows. https://www.youtube.com/@hnasser
- **Security Onion channel** — ML applied to NetFlow/Zeek logs, the practical analog of this project. https://www.youtube.com/@securityonion
- **Corelight channel** (makers of Zeek) — talks on extracting flow features from pcaps. https://www.youtube.com/@corelightinc

---

## Mentor check-in — answer before starting

Before clicking any link, try to answer these in your own words:

1. What's the difference between a **packet** and a **flow**? (This distinction is the whole reason these datasets exist.)
2. Why can ML classify **encrypted** traffic at all — what information leaks even when the payload is unreadable? (Hint: think about what is *not* encrypted.)
3. Which of Random Forest vs 1D-CNN do you expect to need more data, and why?

If any of those feel fuzzy, that tells you exactly which section to start with.
