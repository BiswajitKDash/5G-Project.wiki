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
