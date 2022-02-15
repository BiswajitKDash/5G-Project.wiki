**I will take a very brief note on cellular network, particularly on RAN, and CORE network of 4G and 5G.**
Most information is taken from [**5G Mobile Networks: A Systems Approach, By-Larry Peterson and Oguz Sunay**](https://5g.systemsapproach.org/index.html)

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


