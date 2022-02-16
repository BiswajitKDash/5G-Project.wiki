**I will take a very brief note on cellular network, particularly on RAN, and CORE network of 4G and 5G.**
Most of the information is taken from [**5G Mobile Networks: A Systems Approach, By-Larry Peterson and Oguz Sunay**](https://5g.systemsapproach.org/index.html)

***

# Basic Architecture
- E-UTRAN Node B, also known as Evolved Node B (abbreviated as eNodeB or eNB) for 4G
- gNB (Next generation Node B) for 5G

## Main Components
- _**User Equipment (UE)**_, have traditionally corresponded to smartphones and tablets, but will increasingly include cars, drones, industrial and agricultural machines, robots, home appliances, medical devices, and so on.

Two main subsystems: 
* The Radio Access Network (RAN)  
* The Mobile Core

The _RAN_ manages the radio spectrum, making sure it is used efficiently and meets the quality-of-service requirements of every user.

The _Mobile Core_ is a bundle of functionality (as opposed to a device) that serves several purposes:

* Provides Internet (IP) connectivity for both data and voice services.
* Ensures this connectivity fulfills the promised QoS requirements.
* Tracks user mobility to ensure uninterrupted service.
* Tracks subscriber usage for billing and charging.

![image](https://user-images.githubusercontent.com/99684438/154325585-b1934eb7-f4ba-4903-81c5-45eabe4397b9.png)

Figure. Cellular networks consists of a Radio Access Network (RAN) and a Mobile Core.

- Backhaul Network interconnects the base stations that implement the RAN with the Mobile Core. This network is typically wired, may or may not have the ring topology shown in the Figure, and is often constructed fiber optic.
- Base station has an analog component (depicted by an antenna) and a digital component (depicted by a processor pair).
- The Mobile Core is partitioned into a Control Plane and User Plane.

![image](https://user-images.githubusercontent.com/99684438/154325702-2266cded-6e5f-4747-a70d-6d0ab6e50b43.png)

Figure. Mobile Core divided into a Control Plan and a User Plane, an architectural feature known as CUPS: Control and User Plane Separation

***

## Radio Access Network

- First, each base station establishes the wireless channel for a subscriber’s UE upon power-up or upon handover when the UE is active.
- Using 3GPP terminology, this wireless channel is said to provide a bearer service.
- Second, each base station establishes “3GPP Control Plane” connectivity between the UE and the corresponding Mobile Core Control Plane component, and forwards signaling traffic between the two. This signaling traffic enables UE authentication, registration, and mobility tracking.
- Third, for each active UE, the base station establishes one or more tunnels between the corresponding Mobile Core User Plane component..
- Fourth, the base station forwards both control and user plane packets between the Mobile Core and the UE. These packets are tunnelled over SCTP/IP and GTP/UDP/IP, respectively. 

SCTP (Stream Control Transport Protocol) is an alternative reliable transport to TCP, tailored to carry signaling (control) information for telephony services.

GTP (a nested acronym corresponding to (General Packet Radio Service) Tunneling Protocol) is a 3GPP-specific tunneling protocol designed to run over UDP.

![image](https://user-images.githubusercontent.com/99684438/154325853-7a76bc4b-2769-4006-848e-f562157e1f53.png)

- The connectivity between the RAN and the Mobile Core is IP-based.
- Fifth, each base station coordinates UE handovers with neighboring base stations, using direct station-to-station links.

_**The main takeaway is that the base station can be viewed as a specialized forwarder. In the Internet-to-UE direction, it fragments outgoing IP packets into physical layer segments and schedules them for transmission over the available radio spectrum, and in the UE-to-Internet direction it assembles physical layer segments into IP packets and forwards them (over a GTP/UDP/IP tunnel) to the upstream user plane of the Mobile Core.**_

***

## Mobile Core

- The main function of the Mobile Core is to provide external packet data network (i.e., Internet) connectivity to mobile subscribers, while ensuring that they are authenticated and their observed service qualities satisfy their subscription SLAs.
- The 5G Mobile Core is heavily influenced by the cloud’s march toward a microservice-based (cloud native) architecture.

### 4G Mobile Core

4G core-Evolved Packet Core (EPC), consists of five main components, the first three of which run in the Control Plane (CP) and the second two of which run in the User Plane (UP).

![image](https://user-images.githubusercontent.com/99684438/154325965-cfa8fb07-7d4c-44f4-9a0f-62d01fcf9338.png)

Figure. 4G Mobile Core (Evolved Packet Core).

- MME (Mobility Management Entity): Tracks and manages the movement of UEs throughout the RAN. This includes recording when the UE is not active.
- HSS (Home Subscriber Server): A database that contains all subscriber-related information.
- PCRF (Policy & Charging Rules Function): Tracks and manages policy rules and records billing data on subscriber traffic.
- SGW (Serving Gateway): Forwards IP packets to and from the RAN. Anchors the Mobile Core end of the bearer service to a (potentially mobile) UE, and so is involved in handovers from one base station to another.
- PGW (Packet Gateway): Essentially an IP router, connecting the Mobile Core to the external Internet. Supports additional access-related functions, including policy enforcement, traffic shaping, and charging.

_**Although specified as distinct components, in practice the SGW (RAN-facing) and PGW (Internet-facing) are often combined in a single device, commonly referred to as an S/PGW.**### _

### 5G Mobile Core

- A microservices architecture is a type of application architecture where the application is developed as a collection of services.
- 5G Microservices Architecture will allow the developers to break down the complexity of the 5G ecosystem. The resulting independent components can be developed and implemented individually without mutual interference.

![image](https://user-images.githubusercontent.com/99684438/154326029-243cb18f-d638-4f6f-9fc9-b086d3b92e9a.png)

Figure. 5G Mobile Core (NG-Core).

The following organizes the set of functional blocks into three groups. The first group runs in the Control Plane (CP) and has a **_counterpart in the EPC_**.
- AMF (Core Access and Mobility Management Function): Responsible for connection and reachability management, mobility management, access authentication and authorization, and location services. Manages the mobility-related aspects of the EPC’s MME.
- SMF (Session Management Function): Manages each UE session, including IP address allocation, selection of associated UP function, control aspects of QoS, and control aspects of UP routing. Roughly corresponds to part of the EPC’s MME and the control-related aspects of the EPC’s PGW.
- PCF (Policy Control Function): Manages the policy rules that other CP functions then enforce. Roughly corresponds to the EPC’s PCRF.
- UDM (Unified Data Management): Manages user identity, including the generation of authentication credentials. Includes part of the functionality in the EPC’s HSS.
- AUSF (Authentication Server Function): Essentially an authentication server. Includes part of the functionality in the EPC’s HSS.

The second group also runs in the Control Plane (CP) but does _**not have a direct counterpart in the EPC**_:
- SDSF (Structured Data Storage Network Function): A “helper” service used to store structured data. Could be implemented by an “SQL Database” in a microservices-based system.
- UDSF (Unstructured Data Storage Network Function): A “helper” service used to store unstructured data. Could be implemented by a “Key/Value Store” in a microservices-based system.
- NEF (Network Exposure Function): A means to expose select capabilities to third-party services, including translation between internal and - NRF (NF Repository Function): A means to discover available services. Could be implemented by a “Discovery Service” in a microservices-based system.
- NSSF (Network Slicing Selector Function): A means to select a Network Slice to serve a given UE. Network slices are essentially a way to partition network resources in order to differentiate service given to different users.

The third group includes the one component that runs in **the User Plane (UP)**:
- UPF (User Plane Function): Forwards traffic between RAN and the Internet, corresponding to the S/PGW combination in EPC. In addition to packet forwarding, it is responsible for policy enforcement, lawful intercept, traffic usage reporting, and QoS policing.

The first and third groups are best viewed as a straightforward refactoring of 4G’s EPC, while the second group—despite the gratuitous introduction of new terminology—is 3GPP’s way of pointing to a cloud native solution as the desired end-state for the Mobile Core.

_**The main takeaway is that we can conceptualize the Mobile Core as a graph of services. this called a Service Graph or Service Chain, the latter being more prevalent in NFV-oriented documents. Another term, Service Mesh, has taken on a rather specific meaning in cloud native terminology.**_

***

## Deployment Options

3GPP officially spells out multiple deployment options, which can be summarized as follows.
- Standalone 4G / Stand-Alone 5G
- Non-Standalone (4G+5G RAN) over 4G’s EPC
- Non-Standalone (4G+5G RAN) over 5G’s NG-Core

The second of the three options, which is generally referred to as “NSA“, involves 5G base stations being deployed alongside the existing 4G base stations in a given geography to provide a data-rate and capacity boost. In NSA, control plane traffic between the user equipment and the 4G Mobile Core utilizes (i.e., is forwarded through) 4G base stations, and the 5G base stations are used only to carry user traffic.

![image](https://user-images.githubusercontent.com/99684438/154150031-4893340b-bbe8-4331-bb8f-40fec8449ab7.png)

Figure. NSA and SA options for 5G deployment.

_**Where we to use 4G components or 5G components?**_

As a general rule, we use 4G components—particularly with respect to the Mobile Core, since that’s what’s available in open source today.