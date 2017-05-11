[Home](https://github.com/bemoss/BEMOSS3.5/wiki)>**Overview** | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)



-------------------------------------
![](https://github.com/bemoss/wiki_images/blob/master/Header_Overview.png)



# **What is BEMOSS&trade;?** #

BEMOSS&trade; is a Building Energy Management Open Source Software (BEMOSS&trade;) platform that is engineered to improve sensing and control of equipment in small- and medium-sized commercial buildings. BEMOSS&trade; aims to optimize electricity usage to reduce energy consumption and help implement demand response (DR) programs. This opens up demand side ancillary services markets and creates opportunities for building owner/operators. This in turn can help accelerate development of market-ready products like embedded Building Energy Management (BEM) systems and device controllers for HVAC, lighting and plug loads. BEMOSS aims to offer: scalability, robustness, plug and play, open protocol, interoperability, cost-effectiveness, as well as local and remote monitoring, allowing it to work with load control devices form different manufacturers that operate on different communication technologies and protocols. Currently, BEMOSS supports the following prevalent communication technologies: Ethernet (IEEE 802.3), Serial (RS-485), ZigBee (IEEE 802.15.4) and Wi-Fi (IEEE 802.11); and protocols: BACnet, Modbus, Web, ZigBee API, OpenADR and Smart Energy Profile (SEP) protocols.

-----------------------------------

# **BEMOSS&trade; Key Features** #

BEMOSS&trade; offers the following key features: 

* **Open source, open architecture** – BEMOSS&trade; is an open source operating system that is built upon **[VOLTTRON&trade;](http://gridoptics.pnnl.gov/VOLTTRON/)** – a distributed agent platform developed by Pacific Northwest National Laboratory (PNNL). BEMOSS&trade; is designed to have an open architecture to make it easy for hardware manufacturers to seamlessly interface their devices with BEMOSS&trade;. Software developers can also contribute to adding additional BEMOSS&trade; functionalities and applications. 
* **Plug & play** – BEMOSS&trade; is designed to automatically discover supported load controllers (including smart thermostats, VAV/RTUs, lighting load controllers and plug load controllers) in commercial buildings. Once devices are discovered, BEMOSS&trade; can then monitor and control them and perform the desired functions. 
* **Interoperability** – BEMOSS&trade; is designed to work with load control devices form different manufacturers that operate on different communication technologies and data exchange protocols. These include both new commercially available products that operate on Ethernet, Wi-Fi and ZigBee, as well as legacy devices that operate on serial communications using Modbus RTU and BACnet MS/TP protocols. Currently, BEMOSS supports the following prevalent communication technologies: Ethernet (IEEE 802.3), Serial (RS-485), ZigBee (IEEE 802.15.4) and Wi-Fi (IEEE 802.11); and protocols: BACnet, Modbus, Web, ZigBee API, OpenADR and Smart Energy (SE) protocols.
* **Cost effectiveness** – Implementation of BEMOSS&trade; is deemed to be cost-effective as it is built upon a robust open source platform that can operate on a low-cost single-board computer, such as Odroid. This feature can contribute to its rapid deployment in small- or medium-sized commercial buildings. 
* **Scalability and ease of deployment** – The BEMOSS&trade; software platform is designed with a multi-layer architecture where multiple single-board computers hosting BEMOSS&trade; can communicate among each other and to a master controller to monitor and control a large number of load controllers in a multi-floor and high occupancy building. This makes it possible for a building engineer to deploy BEMOSS&trade; in one zone of a building, be comfortable with its operation, and later on expand the deployment to the entire building to make it more energy efficient.
* **Ability to provide local and remote monitoring** – BEMOSS&trade; provides both local and remote monitoring ability with role-based access control. 
* **Security** –  In addition to built-in security features provided by VOLTTRONTM including agent authorization & authentication, encrypted multi-layer communication and agent validation. BEMOSS has provided enhanced security features, including BEMOSS discovery approval process, encrypted core-to-node communication, thermostat anti-tampering feature and many more. 
* **Support from the Advisory Committee** - BEMOSS has been developed in consultation with an advisory committee from the beginning of the project. BEMOSS advisory committee comprises of representatives from the following 22 organizations: Arlington County Government, Argonne National Laboratory, Automated Logic Corporation, BACnet International, Clark Energy Group LLC, Danfoss Corporations, Dominion Virginia Power (DOM), Eaton Corporation, Echelon Corporation, Electric Power Research Institute (EPRI), Emerson Electric, General Electric – GE Appliances, Honeywell International Inc., ICM Controls, Johnson Controls Inc., Lakeview Group LLC, LG Electronics, McKinstry, Rheem, United Technologies Research Center (UTRC), U.S. Department of Defense (DOD) and Wattstopper. Their involvement allows us to design the BEMOSS operating system across the full spectrum of current state-of-the-art hardware, and their deployment practices.  

![](https://github.com/bemoss/wiki_images/blob/master/Advisory.png)

-----------------------------------

# **Target Buildings and Target Load Types** #

Buildings consume over 40% of the total energy consumption in the U.S. According to U.S. Energy Information Administration (EIA), a vast majority of commercial buildings are relatively small. As shown in the figure below, about half (49.9%) of all commercial buildings are 5,000 square feet or smaller in size. Medium-sized commercial buildings (between 5,001 to 50,000 square feet) constitute almost the other half (44.0%). These buildings typically do not use Building Automation Systems (BAS) to monitor and control their buildings from a central location. This is primarily due to the unavailability of low-cost and simple BAS that can function without the presence of a building engineer on-site.  BEMOSS&trade; operating system has been designed to target small and medium-sized commercial buildings to address this gap.

![Screen Shot 2014-08-18 at 2.33.47 PM.png](https://github.com/bemoss/wiki_images/blob/master/1493430027-Screen%20Shot%202014-08-18%20at%202.33.47%20PM.png)

Figure 1. Percent of total commercial buildings and floor space by size of buildings
(Source: [EIA - Commercial Building Energy Consumption Survey (CBECS)](http://www.eia.gov/consumption/commercial/data/2003/index.cfm?view=consumption#e1a)) 


With respect to load types, there are three major loads in commercial buildings: HVAC, lighting and plug loads. According to the data from EIA, electricity use by HVAC equipment, i.e., space heating, cooling and ventilation accounts for 30% of the total electricity consumption in buildings. Lighting loads constitute the majority share of electricity use at 38%. Electricity use by plug loads, i.e., office equipment, computers, etc. accounts for 6% of total electricity use in buildings. Other loads include water heating, refrigeration, elevators, etc. The figure below illustrates electricity use in buildings by load type. 

![Screen Shot 2014-08-18 at 2.34.07 PM.png](https://github.com/bemoss/wiki_images/blob/master/989949564-Screen%20Shot%202014-08-18%20at%202.34.07%20PM.png)

Figure 2. Electricity consumption by end use for all buildings (source: EIA)

BEMOSS&trade; is designed to control these three major loads in buildings: HVAC, lighting and plug loads. Selected Load controllers with communication features for each of these target load categories are supported by BEMOSS&trade;. 


-----------------------------------

# **List of Supported Communication Technologies and Protocols** #

Various technologies are available that allow communications between BEMOSS&trade; and associated load controllers in a building. These include wired technologies, like: Power Line Communication (PLC), Ethernet and Serial (RS-485); as well as, wireless ones, like: ZigBee, Wi-Fi, Z-wave and EnOcean. 

The full version of BEMOSS&trade; supports the following prevalent communication technologies: Ethernet (IEEE 802.3), Serial (RS-485), ZigBee (IEEE 802.15.4) and Wi-Fi (IEEE 802.11), as summarized in the Table below.

Table 1. Communication technologies supported by BEMOSS&trade;

![Screen Shot 2014-08-18 at 3.11.59 PM.png](https://github.com/bemoss/wiki_images/blob/master/2278434975-Screen%20Shot%202014-08-18%20at%203.11.59%20PM.png)

Devices communicating using the same communication technology may utilize different data exchange protocols. For a building energy management system, there are many protocols that are popular or becoming popular. These are open standard protocols like: BACnet, Modbus, KNX, M-bus, Web, OpenADR and Smart Energy (SE), etc. 

BEMOSS&trade; 3.5 supports the following protocols: BACnet, Modbus, Web, OpenADR and SE protocols, as summarized below.

Table 2. Data Exchange Protocols Supported by BEMOSS&trade;

![Screen Shot 2014-08-30 at 1.03.45 PM.png](https://github.com/bemoss/wiki_images/blob/master/2866012481-Screen%20Shot%202014-08-30%20at%201.03.45%20PM.png)


-----------------------------------

# **System Architecture** #

The BEMOSS&trade; architecture is illustrated in the figure below for a small commercial building with a few load controllers of each type. In this architecture, only one single-board computer (e.g., Odroid) embedded with the BEMOSS&trade; software platform is used to enable monitoring and control features of all load controllers in the building. This embedded system can communicate with different types of load controllers, i.e., thermostats, lighting load controllers and plug load controllers, and sensors/power meters via wireless signals (either Wi-Fi or ZigBee). Local and remote monitoring and control via a smart phone or a tablet are also enabled.

![](https://github.com/bemoss/wiki_images/blob/master/Architecture_Small.png)

Figure 3. BEMOSS&trade; system architecture for small buildings with a few load controllers

For multi-floor buildings with larger number of devices, BEMOSS&trade; can be set up to deploy its multi-layer architecture feature. In this architecture, as shown in the figure below, a BEMOSS&trade; node is responsible for monitoring and control devices on one floor. Each BEMOSS&trade; node communicates with each other and also communicates with the BEMOSS&trade; Core. The BEMOSS&trade; Core is responsible for supervising the overall system operation, managing multiple BEMOSS&trade; nodes, and allowing local and remote access for monitoring and control of all devices in buildings.


![](https://github.com/bemoss/wiki_images/blob/master/Architecture_Multinode.png)

Figure 4. BEMOSS&trade; system architecture for larger buildings 


-----------------------------------------------
# **Software Architecture** #

BEMOSS&trade; is a robust open source operating system for building energy management that is built completely using open source software tools. The entire BEMOSS&trade; system comprises of four layers: User Interface (UI) layer, Application and Data Management Layer, Operating System and Framework layer, and the Connectivity Layer. In addition to these, there are also parallel BEMOSS&trade; databases that help with the storage of all information pertaining to BEMOSS&trade; and help smooth its functioning. The figure below depicts the overall system architecture.

![](https://github.com/bemoss/wiki_images/blob/master/Architecture3.5.png)

Figure 5. BEMOSS&trade; software architecture 


## **Layer 1: User Interface (UI)**  
The BEMOSS&trade; UI layer has two components: user interface and user management. BEMOSS&trade; web UI is a dashboard type interface with visuals and graphs to show current settings of devices in each zone. Authenticated users can also control these devices through an on-site interface. Regarding user management in BEMOSS&trade;, role-based access control is implemented to allow different levels of access to different individuals. For example, building engineers will have full authority to adjust set points and schedules of loads in buildings, while tenants will have limited access to view current status and historical load data, or control selected loads in specific zones. In BEMOSS&trade;, this role-based access control is achieved using access control lists. 

## **Layer 2: Application and Data Management**  
This layer embeds algorithms to allow monitoring and control of hardware devices interfaced with BEMOSS&trade;. Examples of possible applications include demand response, price-based management, planning and scheduling, behavior pattern analysis, load management, as well as alarm/notifications. Apache Cassandra is selected for storing BEMOSS&trade; time-series data in a distributed fashion. A relational database management system (PostgreSQL) is used to satisfy the need to store the metadata for identifying users, devices, and process controls. 

## **Layer 3: Operating System and Framework**  
In this layer, VOLTTRON&trade;, a distributed agent platform developed by Pacific Northwest National Laboratory (PNNL), is chosen as the software platform for BEMOSS&trade;. As shown in the figure below several BEMOSS&trade; agents have been developed, including a device discovery agent, device agents (e.g., thermostat agents, lighting load agents and plug load agents), and other system agent. All agents communicate over VOLTTRON&trade; VIP. The entire BEMOSS system is also designed to allow email/SMS notifications through its alarm/notification app. 

* **Device discovery agent** - is responsible for detecting the presence of devices in a building, querying their model numbers, identifying their APIs and launching a control agent to monitor/control the discovered device. With this approach, there is no need to manually identify each device beforehand using an approach, like bar code or QR code. 

* **Device agent** - includes device agents for thermostat, lighting and plug load. These agents are instantiated to monitor, communicate and control hardware devices after being discovered by the device discovery agent. Once a device agent is initiated, it is assigned particularly to one hardware device. 

* **Other system agents** – Other agents such as the network agent, approval helper agent, applauncher agent and platform monitor agent, are responsible for the functioning of the BEMOSS system by facilitating the packaging, installation, starting, stopping, monitoring and managing the agent execution.

## **Layer 4: Connectivity Layer** 
This layer takes care of the communication between the Operating System and Framework layer and all physical hardware devices. To allow BEMOSS to communicate with hardware devices that use different communication technologies, data exchange protocols and have device functionalities (different device APIs), the BEMOSS team created several API interfaces. Each API interface allows BEMOSS agents to communicate with a group of devices based on their unique APIs. Basically, API interfaces provide a translation service for BEMOSS agents so that agents can get readings and send control commands to devices (without knowing their APIs) using simple function calls: getDeviceStatus and setDeviceStatus. The BEMOSS team also develops auto API translator codes. This allows automated generation of APIs for different devices that follow supported protocols.


-----------------------------------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)