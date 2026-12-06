# RIP-OSPF-Virtual-Link
# Hybrid OSPF & RIP Network Topology with Redistribution & Virtual Link

## 📌 Overview
This project presents a simulated network topology in **Cisco Packet Tracer** combining **Multi-Area OSPF** on the left side with **RIP** on the right side. It demonstrates multi-area routing design, connecting a non-backbone area to the backbone using an **OSPF Virtual Link**, and exchanging routes between OSPF and RIP via **Route Redistribution** on the ASBR[cite: 4].

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built using **Cisco 2911 routers** (with **HWIC-2T** serial interface cards for WAN links), **Cisco 2960 switches** for local switching, and standard **PCs** as end devices. Used **Serial cables** between routers and **Copper Straight-Through cables** to connect routers to switches and switches to end devices[cite: 4].
* **OSPF & RIP Routing:** Configured **Multi-Area OSPF** across the left side of the network and **RIP** across the right side to provide connectivity within each routing domain[cite: 4].
* **Route Redistribution (ASBR):** Configured mutual **redistribution** between **OSPF** and **RIP** on the **ASBR** router so routes from both routing protocols can be learned and reached across the entire network[cite: 4].
* **OSPF Virtual Link:** Configured manual **Router IDs** and implemented an **OSPF Virtual Link** to solve the issue of a non-backbone area not having a direct connection to **Area 0**, ensuring proper routing information exchange across the OSPF domain[cite: 4].

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations, you can view them in the separate configuration file here: 👉 [Config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
