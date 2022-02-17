_Acknowledgement: Note is taken from [5G Mobile Networks: A Systems Approach, By Larry L. Peterson and Oğuz Sunay
](https://5g.systemsapproach.org/disaggregate.html)_


**In this page, we will talk about the RAN’s internal structure and how the RAN is transferring to 5G, how the structure dis-aggregated, distributed, and implemented.**

***

# RAN Internals
- First the packet processing pipeline, and then showing how these stages can be dis-aggregated, distributed and implemented.

## 1. Packet Processing Pipeline
- Packet processing pipeline implemented in base station (running left-to-right for packets sent to the UE).
- Its like a protocol stack, implemented by 3GPP.

![image](https://user-images.githubusercontent.com/99684438/154323212-c36432d5-8aed-43a1-8800-e46eb716de3e.png)

Figure 1. RAN processing pipeline, including both user and control plane components.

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

Figure 2. Split-RAN processing pipeline distributed across a Central Unit (CU), Distributed Unit (DU), and Radio Unit (RU).

- A single Central Unit (CU) running in the cloud serves multiple Distributed Units (DUs), each of which in turn serves multiple Radio Units (RUs).
- RRC (centralized in the CU) is responsible for only near-real-time configuration and control decision making, while the Scheduler that is part of the MAC stage is responsible for all real-time scheduling decisions.

![image](https://user-images.githubusercontent.com/99684438/154327190-0e91bff8-2839-4d66-8f70-c94b1e1c01c1.png)

Figure 3. Split-RAN hierarchy, with one CU serving multiple DUs, each of which serves multiple RUs.

- Because scheduling decisions for radio transmission are made by the MAC layer in real time, a DU needs to be “near” (within 1ms) the RUs it manages. One familiar configuration is to co-locate a DU and an RU in a cell tower. But when an RU corresponds to a small cell, many of which might be spread across a modestly-sized geographic area (e.g., a mall, campus, or factory), then a single DU would likely service multiple RUs. The use of mmWave in 5G is likely to make this later configuration all the more common.
-  The split-RAN changes the nature of the Backhaul Network, which in 4G connected the base stations (eNBs) back to the Mobile Core. With the split-RAN there are multiple connections, which are officially labeled as follows:

* * RU-DU connectivity is called the Fronthaul
* * DU-CU connectivity is called the Midhaul
* * CU-Mobile Core connectivity is called the Backhaul

- CU is that one might co-locate the CU and Mobile Core in the same cluster.
- Midhaul then effectively serves the same purpose as the original backhaul, and the fronthaul is constrained by the predictable/low-latency requirements of the MAC stage’s real-time scheduler.
- CU encompasses two functional blocks—the RRC and the PDCP—which lie on the RAN’s control plane and user plane, respectively. This separation is consistent with the idea of CUPS introduced Mobile core, and plays an increasingly important role when the RAN is implemented. **_Two parts are typically referred to as the CU-C and CU-U_**, respectively.

***

## 3. Software-Defined RAN

- SD-RAN-implemented by SDN principles.
- RRC from previous figure is partitioned into two sub-components: the one on the left provides a 3GPP-compliant way for the _RAN to interface to the Mobile Core’s control plane_, while the one on the right opens a new programmatic API for exerting software-based control over the pipeline that implements _the RAN user plane_.

![image](https://user-images.githubusercontent.com/99684438/154336410-a4826c2b-76d8-47c1-b1d1-0fe1a11cdc43.png)

Figure 4. RRC disaggregated into a Mobile Core facing control plane component and a Near-Real-Time Controller.

- Left sub-component simply forwards control packets between the Mobile Core and the PDCP, providing a path over which the Mobile Core can communicate with the UE for control purposes.
- right sub-component implements the core of the RRC’s control functionality. This component is commonly referred to as the **RAN Intelligent Controller (RIC)** in O-RAN architecture documents. The “_Near-Real Time_” qualifier indicates the RIC is part of 10-100ms control loop implemented in the CU, as opposed to the ~1ms control loop required by the MAC scheduler running in the DU.
- All constituent parts of the RRC, plus the PDCP, form the CU.

![image](https://user-images.githubusercontent.com/99684438/154337970-8bc593a2-a556-4471-88b1-1bdf4b9cf43f.png)

Figure 5. Example set of control applications running on top of Near-Real-Time RAN Controller.

- The Near-RT RIC implemented as an SDN Controller hosting a set of SDN control apps. 
- The RIC maintains a RAN Network Information Base (R-NIB)–a common set of information that can be consumed by numerous control apps. The R-NIB includes _time-averaged CQI values _and other per-session state (e.g., GTP tunnel IDs, QCI values for the type of traffic), while the _MAC (as part of the DU) maintains the instantaneous CQI values required by the real-time scheduler_. The states of R-NIB can be found here: [R-NIB States](https://5g.systemsapproach.org/ran.html#fig-ran-controller).
- The right-most control apps, _**RAN Slicing**_ , is the most ambitious in that it introduces a new capability: Virtualizing the RAN.
- The next three (RF Configuration, Semi-Persistent Scheduling, Cipher Key Assignment) are examples of _**configuration-oriented applications**_. They provide a programmatic way to manage seldom-changing configuration state, thereby enabling zero-touch operations.
- The left-most four example **_Control Applications_** are the sweet spot for SDN, with its emphasis on _central control over distributed forwarding_. These functions—Link Aggregation Control, Interference Management, Load Balancing, and Handover Control—are currently implemented by individual base stations with only local visibility, but they have global consequences. The **_SDN approach is to collect the available input data centrally, make a globally optimal decision_**, and then push the respective control parameters back to the base stations for execution.
- Besides the space of potential control apps as either config-oriented or control-oriented, another possible characterization is based on the current practice of controlling the mobile link at two different levels. At a fine-grain level, per-node and per-link control is conducted using Radio Resource Management (RRM) functions that are distributed across the individual base stations. RRM functions include scheduling, handover control, link and carrier aggregation control, bearer control, and access control. At a coarse-grain level, regional mobile network optimization and configuration is conducted using Self-Organizing Network (SON) functions. These functions oversee neighbor lists, manage load balancing, optimize coverage and capacity, aim for network-wide interference mitigation, centrally configure parameters, and so on. As a consequence of these two levels of control, it is not uncommon to see reference to RRM Applications and SON Applications, respectively, in O-RAN documents for SD-RAN.

***

## 4. Architect to Evolve

- RAN internals disaggregation is being pursued in multiple tiers.

![image](https://user-images.githubusercontent.com/99684438/154349461-068b8c19-cab3-4870-9b8b-a8f8337cc541.png)

Figure 6. Three tiers of RAN disaggregation: (a) horizontal, (b) vertical CUPS, and (c) vertical SDN.

- In the first tier of disaggregation, 3GPP standards provide multiple options of how horizontal RAN splits can take place. Horizontal disaggregation basically splits the RAN pipeline shown in Figure 1 into independently operating components. Figure 6 (a) illustrates horizontal disaggregation of the RAN from a single base station into three distinct components: CU, DU and RU. 3GPP defines the N2 and N3 interfaces between the RAN and the Mobile Core.
- The second tier of disaggregation is vertical, focusing on control/user plane separation (CUPS) of the CU, and resulting in CU-U and CU-C shown in Figure 6 (b). The control plane in question is the 3GPP control plane, where the CU-U realizes a pipeline for user traffic and the CU-C focuses on control message signaling between Mobile Core and the disaggregated RAN components (as well as to the UE). The O-RAN specified interfaces between these disaggregated components.
- The third tier follows the SDN paradigm by carrying vertical disaggregation one step further. It does this by separating most of RAN control (RRM functions) from the disaggregated RAN components, and logically centralizing them as applications running on an SDN Controller, which corresponds to the Near-RT RIC shown previously in Figures 4 and 5. This SDN-based vertical disaggregation is repeated here in Figure 6 (c).
- A1 interface: also called OSS/BSS (Operations Support System / Business Support System) in the Telco world—is the source of RAN configuration settings and business logic needed to operate a network.
- A requirement of the E2 interface is that it be able to connect the Near-RT RIC to different types of RAN elements.

**Read more about the interfaces from [Architect to Evlolve](https://5g.systemsapproach.org/ran.html#fig-disagg)**