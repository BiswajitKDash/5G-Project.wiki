_Acknowledgement: Note is taken from [5G Mobile Networks: A Systems Approach, By Larry L. Peterson and Oğuz Sunay](https://5g.systemsapproach.org/cloud.html#)_


# Cloudification of Access

**The cellular network is undergoing a dramatic transformation.**

## 1. Multi-Cloud

The cloud has fundamentally changed the way we compute, and more importantly, the pace of innovation. It has done this through a combination of the following.
- Disaggregation: Breaking vertically integrated systems into independent components with open interfaces.
- Virtualization: Being able to run multiple independent copies of those components on a common hardware platform.
- Commoditization: Being able to elastically scale those virtual components across commodity hardware bricks as workload dictates.

![image](https://user-images.githubusercontent.com/99684438/154560378-d2ccb91c-5a6d-444b-9b78-12efdb6344f0.png)

Figure. A collection of multi-tenant clouds—including virtualized RAN resources alongside conventional compute, storage, and network resources—hosting both Telco and Over-the-Top (OTT) services and applications. 

_**Multi-tenant clouds:**_ Multitenancy is when several different cloud customers are accessing the same computing resources, such as when several different companies are storing data on the same physical server. In a multi-tenant cloud environment, a public cloud provider gives each of its customers a separate, secure space for storing data and projects. Each user can access only its own stored information, and the cloud provider's complex suite of permissions and security prevents other customers from accessing this content.

- In figure, global cloud spanning edge clouds, private Telco clouds, and the familiar public clouds.
- Each individual cloud site is potentially owned by a different organization (this includes the cell towers, as well), and as a consequence, each site will likely be multi-tenant in that it is able to host (and isolate) applications on behalf of many other people and organizations. 

***

## 2. EdgeCloud-as-a-Service

As illustrated in below Figure, the idea is to deploy an edge cloud in enterprises, configured with the user plane components of the RAN and Mobile Core (along with any edge services the enterprise wants to run locally), and then manage that edge deployment from the central cloud. The central cloud would run a management portal for the edge cloud, along with the control plane of the Mobile Core. This is similar to the multi-cloud configuration discussed in Section 5.2, except with the added feature of being able to manage multiple edge deployments from one central location.

![image](https://user-images.githubusercontent.com/99684438/154564124-c85bf742-2d60-4842-ab2a-896826ee2ab9.png)

Figure. EdgeCloud-as-a-Service, a managed service, with RAN and Mobile Core user plane components running in the enterprise, and the control plane of the Mobile Core (along with a management portal) running centrally in the public cloud.

-  Advantage: low-latency communication required for real-time controlling of large numbers of mobile devices.
- Open source variant: Aether- ONF-operated ECaaS with 4G/5G support, built from the open source components.

![image](https://user-images.githubusercontent.com/99684438/154564710-9fc18cfe-48ef-4976-a8ac-091f7d3e8160.png)

Figure. Aether is an ONF-operated EdgeCloud-as-a-Service built from the SD-RAN and disaggregated Mobile Core components. Aether includes a centralized operations portal running in the Public Cloud.

- Each edge site in the above Figure corresponds to a CORD POD we learned before.

***

## Research Opportunities

A wealth of research problems need to be addressed, many of which are a consequence of the blurring line between access networks and the edge cloud referring access-edge. Some example challenges/opportunities.

- **Multi-Access:** The access-edge will need to support multiple access technologies (e.g., WiFi, 5G, fiber), and allow users to seamlessly move between them. Research is needed to break down existing technology silos, and design converged solutions to common problems (e.g., security, mobility, QoS).
- **Heterogeneity:** Since the access-edge will be about low-latency and high-bandwidth connectivity, much edge functionality will be implemented by programming the forwarding pipeline in white-box switches, and more generally, will use other domain-specific processors (e.g., GPUs, TPUs). Research is needed to tailor edge services to take advantage of heterogeneous resources, as well as how to construct end-to-end applications from such a collection of building blocks.
- **Virtualization:** The access-edge will virtualize the underlying hardware using a range of techniques, from VMs to containers to serverless functions, interconnected by a range of L2, L3, and L4/7 virtual networks, some of which will be managed by SDN control applications. Research is needed to reconcile the assumptions made about by cloud native services and access-oriented Virtualized Network Functions (VNFs) about how to virtualize compute, storage, and networking resources.
- **Multi-Tenancy:** The access-edge will be multi-tenant, with potentially different stakeholders (operators, service providers, application developers, enterprises) responsible for managing different components. It will not be feasible to run the entire access-edge in a single trust domain, as different components will operate with different levels of autonomy. Research is needed to minimize the overhead isolation imposes on tenants.
- **Customization:** Monetizing the access-edge will require the ability to offer differentiated and customized services to different classes of subscribers/applications. Sometimes called _network slicing _, this involves support for performance isolation at the granularity of service chains—the sequence of functional elements running on behalf of some subscriber. Research is needed to enforce performance isolation in support of service guarantees.
- N**ear-Real Time:** The access-edge will be a highly dynamic environment, with functionality constantly adapting in response to mobility, workload, and application requirements. Supporting such an environment requires tight control loops, with control software running at the edge. Research is needed to analyze control loops, define analytic-based controllers, and design dynamically adaptable mechanisms.
- **Data Reduction:** The access-edge will connect an increasing number of devices (not just humans and their handsets), all of which are capable of generating data. Supporting data reduction will be critical, which implies the need for substantial compute capacity (likely including domain-specific processors) to be available in the access-edge. Research is needed to refactor applications into their edge-reduction/backend-analysis subcomponents.
- **Distributed Services:** Services will become inherently distributed, with some aspects running at the access-edge, some aspects running in the datacenter, and some running on-premises or in an end device (e.g., on-vehicle). Supporting such an environment requires a _multi-cloud solution_ that is decoupled from any single infrastructure-based platform, with research needed to develop heuristics for function placement.
- **Scalability:** The access-edge will potentially span thousands or even tens of thousands of edge sites. Scaling up the ability to remotely orchestrate that many edge sites (even at just the infrastructure level) will be a qualitatively different challenge than managing a single datacenter. Research is needed to scale both the edge platform and widely deployed edge services.

_**To better understand the research opportunity at the access-edge, see [Democratizing the Network Edge](https://ccronline.sigcomm.org/wp-content/uploads/2019/05/acmdl19-289.pdf). ACM SIGCOMM CCR, April 2019.**_