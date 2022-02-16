**In this page, we will talk about the RAN’s internal structure and how the RAN is transferring to 5G, how the structure dis-aggregated, distributed, and implemented.**

***

# RAN Internals
- First the packet processing pipeline, and then showing how these stages can be dis-aggregated, distributed and implemented.

## 1. Packet Processing Pipeline
- Packet processing pipeline implemented in base station (running left-to-right for packets sent to the UE).
- Its like a protocol stack, implemented by 3GPP.

![image](https://user-images.githubusercontent.com/99684438/154323212-c36432d5-8aed-43a1-8800-e46eb716de3e.png)

Figure. RAN processing pipeline, including both user and control plane components.

- RRC (Radio Resource Control) → Responsible for configuring the coarse-grain and policy-related aspects of the pipeline. The RRC runs in the RAN’s control plane; it does not process packets on the user plane.
- PDCP (Packet Data Convergence Protocol) → Responsible for compressing and decompressing IP headers, ciphering and integrity protection, and making an “early” forwarding decision (i.e., whether to send the packet down the pipeline to the UE or forward it to another base station).
- RLC (Radio Link Control) → Responsible for segmentation and reassembly, including reliably transmitting/receiving segments by implementing a form of ARQ (automatic repeat request).
- MAC (Media Access Control) → Responsible for buffering, multiplexing and demultiplexing segments, including all real-time scheduling decisions about what segments are transmitted when. Also able to make a “late” forwarding decision (i.e., to alternative carrier frequencies, including Wi-Fi).
- PHY (Physical Layer) → Responsible for coding and modulation (as discussed in an earlier chapter), including FEC.

Scheduler running in the MAC stage implements the “main loop” for outbound traffic, reading data from the upstream RLC and scheduling transmissions to the downstream PHY.

***

## 2. Split RAN
- How the functionality outlined above is partitioned between physical elements, and hence, “split” across centralized and distributed locations.
- 3GPP standard has been extended to allow for multiple split-points, with the partition shown in below figure is pursued by the operator-led O-RAN (Open RAN) Alliance.

![image](https://user-images.githubusercontent.com/99684438/154327331-c7c76b08-626c-431b-9d93-210e22094f25.png)

Figure. Split-RAN processing pipeline distributed across a Central Unit (CU), Distributed Unit (DU), and Radio Unit (RU).

- A single Central Unit (CU) running in the cloud serves multiple Distributed Units (DUs), each of which in turn serves multiple Radio Units (RUs).
- RRC (centralized in the CU) is responsible for only near-real-time configuration and control decision making, while the Scheduler that is part of the MAC stage is responsible for all real-time scheduling decisions.

![image](https://user-images.githubusercontent.com/99684438/154327190-0e91bff8-2839-4d66-8f70-c94b1e1c01c1.png)

Figure. Split-RAN hierarchy, with one CU serving multiple DUs, each of which serves multiple RUs.

- Because scheduling decisions for radio transmission are made by the MAC layer in real time, a DU needs to be “near” (within 1ms) the RUs it manages. One familiar configuration is to co-locate a DU and an RU in a cell tower. But when an RU corresponds to a small cell, many of which might be spread across a modestly-sized geographic area (e.g., a mall, campus, or factory), then a single DU would likely service multiple RUs. The use of mmWave in 5G is likely to make this later configuration all the more common.
-  The split-RAN changes the nature of the Backhaul Network, which in 4G connected the base stations (eNBs) back to the Mobile Core. With the split-RAN there are multiple connections, which are officially labeled as follows:

* * RU-DU connectivity is called the Fronthaul
* * DU-CU connectivity is called the Midhaul
* * CU-Mobile Core connectivity is called the Backhaul

- CU is that one might co-locate the CU and Mobile Core in the same cluster.
- Midhaul then effectively serves the same purpose as the original backhaul, and the fronthaul is constrained by the predictable/low-latency requirements of the MAC stage’s real-time scheduler.
- CU encompasses two functional blocks—the RRC and the PDCP—which lie on the RAN’s control plane and user plane, respectively. This separation is consistent with the idea of CUPS introduced Mobile core, and plays an increasingly important role when the RAN is implemented. **_Two parts are typically referred to as the CU-C and CU-U_**, respectively.


