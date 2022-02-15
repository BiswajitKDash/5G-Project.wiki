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
* The Mobile Core. 

The _RAN_ manages the radio spectrum, making sure it is used efficiently and meets the quality-of-service requirements of every user.

The _Mobile Core_ is a bundle of functionality (as opposed to a device) that serves several purposes:

* Provides Internet (IP) connectivity for both data and voice services.
* Ensures this connectivity fulfills the promised QoS requirements.
* Tracks user mobility to ensure uninterrupted service.
* Tracks subscriber usage for billing and charging.

![image](https://user-images.githubusercontent.com/99684438/154143067-e7ce60b5-d75b-4653-a694-4f081200f40c.png)

Figure. Cellular networks consists of a Radio Access Network (RAN) and a Mobile Core.

- Backhaul Network interconnects the base stations that implement the RAN with the Mobile Core. This network is typically wired, may or may not have the ring topology shown in the Figure, and is often constructed fiber optic.
- Base station has an analog component (depicted by an antenna) and a digital component (depicted by a processor pair).
- The Mobile Core is partitioned into a Control Plane and User Plane.

![image](https://user-images.githubusercontent.com/99684438/154143775-694c9833-95e2-4428-b0d5-5e38194c787c.png)

Figure. Mobile Core divided into a Control Plan and a User Plane, an architectural feature known as CUPS: Control and User Plane Separation

## Radio Access Network

- First, each base station establishes the wireless channel for a subscriber’s UE upon power-up or upon handover when the UE is active.
- Using 3GPP terminology, this wireless channel is said to provide a bearer service.
- Second, each base station establishes “3GPP Control Plane” connectivity between the UE and the corresponding Mobile Core Control Plane component, and forwards signaling traffic between the two. This signaling traffic enables UE authentication, registration, and mobility tracking.
- Third, for each active UE, the base station establishes one or more tunnels between the corresponding Mobile Core User Plane component..
- Fourth, the base station forwards both control and user plane packets between the Mobile Core and the UE. These packets are tunnelled over SCTP/IP and GTP/UDP/IP, respectively. 

SCTP (Stream Control Transport Protocol) is an alternative reliable transport to TCP, tailored to carry signaling (control) information for telephony services.

GTP (a nested acronym corresponding to (General Packet Radio Service) Tunneling Protocol) is a 3GPP-specific tunneling protocol designed to run over UDP.

![image](https://user-images.githubusercontent.com/99684438/154144802-ffaedad9-2fca-42a0-9b68-c40a3164399c.png)

- The connectivity between the RAN and the Mobile Core is IP-based.
- Fifth, each base station coordinates UE handovers with neighboring base stations, using direct station-to-station links.

_**The main takeaway is that the base station can be viewed as a specialized forwarder. In the Internet-to-UE direction, it fragments outgoing IP packets into physical layer segments and schedules them for transmission over the available radio spectrum, and in the UE-to-Internet direction it assembles physical layer segments into IP packets and forwards them (over a GTP/UDP/IP tunnel) to the upstream user plane of the Mobile Core.**_
