_Acknowledgement: Note is taken from [5G Mobile Networks: A Systems Approach, By Larry L. Peterson and Oğuz Sunay
](https://5g.systemsapproach.org/disaggregate.html)_


# Advanced Capabilities: RAN 
********Details can be read from [Advanced Capabilities](https://5g.systemsapproach.org/disaggregate.html#)********

## Optimized Data Plane

********Details can be read from [Optimized Data Plane](https://5g.systemsapproach.org/disaggregate.html#optimized-data-plane)********

- Decoupling control and data code paths allows them to be optimized independently. data plane is analogous to the user plane.

![image](https://user-images.githubusercontent.com/99684438/154358148-a42a0c37-db27-4d19-a562-daf573d49969.png)

Figure 1. End-to-end disaggregated system, including Mobile Core and Split-RAN.

- Organized according to the major subsystems: Mobile Core, Central Unit (CU), Distributed Unit (DU), and Radio Unit (RU). The figure also shows one possible mapping of these subsystems onto physical locations, with the first two co-located in a Central Office and the latter two co-located in a cell tower. As discussed earlier, other configurations are also possible.

![image](https://user-images.githubusercontent.com/99684438/154358643-e04de0b7-9466-46d5-b076-d7c0cf40ea15.png)

Figure 2. Implementing data plane elements of the User Plane in programmable switches.

- Figure 2 shows why we disaggregated these components: it allows us to realize the three user plane elements (PGW-U, SGW-U, PDCP-U) in switching hardware. _**The important takeaway is that the RAN and Mobile Core user plane can be mapped directly onto an SDN-enabled data plane.**_
- SDN-prescribed control/data plane disaggregation comes with an implied implementation strategy, namely, the use of a scalable and highly available Network Operating System (NOS). Like a traditional OS, a NOS sits between application programs (control apps) and the underlying hardware devices (whitebox switches), providing higher levels abstractions (e.g., network graph) to those applications, while hiding the low-level details of the underlying hardware. Here ONOS (Open Network Operating System) as an example NOS, where PGW-C, SGW-C, and PDCP-C are all realized as control applications running on top of ONOS.

![image](https://user-images.githubusercontent.com/99684438/154358864-bf5f99ae-b4db-458d-b385-bc3c876a716a.png)

Figure 3. Control Plane elements of the User Plane implemented as Control Applications running on an SDN Controller (e.g., ONOS).

- Figure 3 shows one possible configuration in which the underlying switches are interconnected to form a leaf-spine fabric. Keep in mind that the linear sequence of switches implied by Figure 26 is logical, but that in _no way restricts the actual hardware to the same topology_. The reason we use a _**leaf-spine topology is related to our ultimate goal of building an edge cloud**_, and leaf-spine is the prototypical structure for such cloud-based clusters. _**The big takeaway is that the control plane components of the 5G overlay can be realized as control applications for an SDN-based underlay.**_

***

## Multi-Cloud

******Details can be read from [Multi-Cloud](https://5g.systemsapproach.org/disaggregate.html#multi-cloud)******

- different functions can be placed in different physical locations. This allows for simpler (less expensive) hardware in remote locations, where there are often space, power, and cooling constraints.
- distributing the more centralized elements across multiple clouds, including large datacenters.
- Figure 4 shows the resulting multi-cloud realization of the Mobile Core

![image](https://user-images.githubusercontent.com/99684438/154364322-fe3ccb4f-850a-4f03-8c67-1044e0867242.png)

Figure 4. Multi-Cloud implementation, with MME, HSS, PCRF and Control Plane elements of the PGW and SGW running in a centralized cloud.

- user plane at the edge of the network (e.g., in the Central Office) and move control plane to a centralized cloud. (**PDCP-U renamed as the CU-U**)
- _**Why we need this?**_ Just like the DU and RU, the Edge Cloud likely has limited resources. If we want room to run new edge services there, it helps to move any components that need not be local to a larger facility with more abundant resources. Centralization also facilitates collecting and analyzing data across multiple edge locations, which is harder to do if that information is distributed over multiple sites._ Another reason_ worth calling out is that it lowers the barrier for anyone (not just the companies that own and operate the RAN infrastructure) to offer mobile services to customers. These entities are called _**MVNOs (Mobile Virtual Network Operators)**_ and one clean way to engineer an MVNO is to run your own Mobile Core in a cloud of your choosing.

_**Keeping the user plane elements of the mobile core at the edge makes it possible to “break out” local traffic without having to traverse a “hairpin” route that goes through a central site. This has the potential to dramatically reduce latency for any edge-hosted services.**_

***

## Network Slicing

- _**One of the most compelling value propositions of 5G is the ability to differentiate the level of service offered to different applications and customers.**_ Differentiation, of course, is key to being able to charge some customers more than others. It is also necessary to support applications with widely varying requirements. For example, streaming video requires high bandwidth but can tolerate larger latencies, while IoT has minimal bandwidth needs but sometimes requires extremely low and predictable latencies, and entails connecting a massively scalable number of devices.

- The mechanism that supports this sort of differentiation is called network slicing, and it fundamentally comes down to scheduling, both in the **RAN (deciding which segments to transmit)** and in the **Mobile Core** (scaling microservice instances and placing those instances on the available servers).

- A network slice is a realization of the QoS Class Identifier (QCI) discussed earlier. 3GPP specifies a standard set of network slices, called Standardized Slice Type (SST) values. For example, SST 1 corresponds to mobile broadband, SST 2 corresponds to Ultra-Reliable Low Latency Communications, SST 3 corresponds to Massive IoT, and so on. It is also possible to extend this standard set with additional slice behaviors, as well as define multiple slices for each SST (e.g., to further differentiate subscribers based on priority).

### RAN Slicing

**(A brief look back before going to RAN Slicing: [Read Chapter 2: Radio Transmission](https://5g.systemsapproach.org/primer.html#)**___

**The transmitter must receive feedback from every receiver to judge how to best utilize the wireless medium on their behalf. 3GPP specifies a Channel Quality Indicator (CQI) for this purpose, where in practice the receiver sends a CQI status report to the base station periodically (e.g., every millisecond in LTE). These CQI messages report the observed signal-to-noise ratio, which impacts the receiver’s ability to recover the data bits. _The base station then uses this information to adapt how it allocates the available radio spectrum to the subscribers it is serving, as well as which coding and modulation scheme to employ. All of these decisions are made by the scheduler._)**

![image](https://user-images.githubusercontent.com/99684438/154532887-b47f770b-106f-4fa6-a57a-1a75ef9ef485.png)

Figure. Scheduler allocating resource blocks to UEs.

- The key to network slicing is to add a layer of indirection.

![image](https://user-images.githubusercontent.com/99684438/154534688-b37dd3f3-1787-463d-8e53-350a665ffa8a.png)

Figure. Wireless Hypervisor mapping virtual resource blocks to physical resource blocks.
- Above figure, the idea is to perform a second mapping of Virtual RBs to Physical RBs. This sort of virtualization is common in resource allocators throughout computing systems because we want to separate how many resources are allocated to each user from the decision as to which physical resources are actually assigned. This virtual-to-physical mapping is performed by a layer typically known as a _**Hypervisor**_, and the important thing to keep in mind is that it is totally agnostic about which user’s segment is affected by each translation.

![image](https://user-images.githubusercontent.com/99684438/154536384-82b1e8e3-be8b-47dc-90d8-247ae03aeb7e.png)

Figure. Multiple schedulers running on top of wireless hypervisor.

- Having decoupled the Virtual RBs from Physical RBs, it is now possible to define multiple Virtual RB sets (of varying sizes), each with its own scheduler.

![image](https://user-images.githubusercontent.com/99684438/154536523-c71c4f39-7e78-46a4-9ef8-85e5095aeaa9.png)

Figure. Centralized near-real-time control applications cooperating with distributed real-time RAN schedulers.

- Going one level deeper in the implementation details, the real-time scheduler running in each DU receives high-level directives from the near-real-time scheduler running in the CU, and as depicted in Figure 32, the DUs follow these directives in making their scheduling decisions on a per-slice basis. A single RAN Slicing control application is responsible for the macro-scheduling decision by allocating resources among a set of slices. 

In summary, the goal of RAN slicing is to programmatically create virtual RAN nodes (base stations) that operate on the same hardware and share the spectrum resources according to a given policy for different applications, services, users, and so on. Tying RAN slicing back to RAN disaggregation, one can imagine several possible configurations: all of which assume slices share the antennas and RF components, which is effectively the RU: (a) RAN slices share RU, DU, CU-U and CU-C; (b) RAN slices share RU and DU, but have their own CU-U and CU-C; (c) RAN slices share RU, CU-U and CU-C, but have their own DU; and (d) RAN slices share RU, but have their own DU, CU-U and CU-C.

![image](https://user-images.githubusercontent.com/99684438/154536811-5f64039c-b326-4794-b610-038cc70a3c4e.png)

Figure. Four possible configurations of a disaggregated RAN in support of RAN slicing.

### Core Slicing

Read from [Core Slicing](https://5g.systemsapproach.org/disaggregate.html#core-slicing)