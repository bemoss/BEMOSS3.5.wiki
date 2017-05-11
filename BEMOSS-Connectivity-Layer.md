[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources)>**Connectivity** | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)

-------------------------------------
# **Layer 4: BEMOSS&trade; Connectivity Layer** #

This layer takes care of the communication between the Operating Systems Framework layer with all physical hardware devices. This encompasses different communication technologies, data exchange protocols and device functionalities. For this layer to work properly, physical communication mediums should be properly setup and configured. In this section, communication technologies and their corresponding setups for the connectivity layer, data exchange protocols and message interpretation functions, and supported functionalities of hardware devices are discussed.


### **4.1 Communication Set up** ###

To allow BEMOSS&trade; to interface with WiFi, Ethernet and Serial (RS-485) devices, certain physical communication mediums must be set up:
* For Wi-Fi devices, a Wireless Local Area Network (WLAN) should be setup by using existing wireless infrastructure in the building or by using wireless routers which can setup new wireless network. Both Wi-Fi hardware devices and BEMOSS&trade; must be configured to join the same network.
* For Ethernet devices, all Ethernet devices are connected via Ethernet cables and switches. Then, Ethernet devices must be configured such that they are in the same subnet with BEMOSS&trade;. Routers can be used to route messages between devices in different subnets.
* For Serial (RS-485) devices, these devices are connected using physical wires. These devices may also be interfaced with BEMOSS&trade; via a router (for example, a BACnet IP to MS/TP router).

Once physical communication mediums are setup and properly configured, different layers of communication technologies can take care of message transmit/receive functions over physical mediums. Hence, the connectivity layer of BEMOSS&trade; only needs to take care of data exchange protocols and message interpretation functions.


### **4.2 Data Exchange and Message Interpretation** ###
Currently, BEMOSS&trade; supports HTTP, HTTPS, BACnet, Modbus, and web service-based data exchange protocols (e.g., XML, JSON). Software components/drivers in the connectivity layer: 

* Handle details of data exchange protocols based on the API of hardware devices, 
* Provide a simplified API for the upper layer of BEMOSS&trade; based on required device functionalities, and 
* Interpret messages between these two APIs. 

API translator is developed in the Connectivity layer for each compatible device, which simplifies the task of agent developers by providing abstraction over details of communication technologies and protocols. 

### **4.3 API Translator**
Each hardware device that is supported in BEMOSS&trade; has an API translator in the connectivity layer of the BEMOSS&trade;. API translator includes codes to utilize the API of the device to communicate with the device. It handles all details of the device specific communications, and offers simple methods for the agent to get data or send commands to the device.

Each API translator maintains a list of attributes and capabilities. 

* **Attributes** are the parameters that can be extracted from the device. These include data or settings of the device. For example, temperature, mode of operation, set point, etc. can be attributes for the API translator of a thermostat. 
* **Capabilities** can be used by the agent using API translator. These capabilities are in the form of methods that can be called by an agent to perform operations on the device.

All the API translators of any BEMOSS&trade; devices will offer the following five methods:

* **API_info:** This method returns a list of dictionaries which contains supported BEMOSS&trade; device attributes. Based on the values of dictionary platform_initiator builds BEMOSS&trade; supported devices table on the postgresql database. 
* **dashboard_view:** This method returns a dictionary with values representing the parameters of the device which are to be displayed on the BEMOSS&trade; dashboard. Hence, it contains the succinct and crucial device monitoring parameters 
* **ontology:** This method maps the device specific parameters to the format in which equivalent parameter is represented in the BEMOSS&trade;.
* **discover:** By adhering to the device specific protocol, this method discovers the connected device within the network. It may additionally return discovered device attributes independently or by calling the getDeviceModel method.
* **getDeviceStatus:** sends data request to a device following its API. It then receives and parses the response data (readings) and provides the data to the control agent. Device data vary from one device type to another. For example, a thermostat can give data, like current temperature, operating mode, set point, fan speed/mode, humidity, etc. A smart plug can give data, like current status (ON/OFF), power consumption, etc. The control agent may call the getDeviceStatus method to receive these data in corresponding variables
* **convertDeviceStatus:** This method utilizes ontology method to convert device specific parameters into equivalent BEMOSS&trade; parameters. By doing this, it is made sure that a similar parameter displayed by different vendors have a same name on the BEMOSS&trade; platform.

Since these methods are generic for any BEMOSS&trade; device, these are encoded as abstract datatype in BaseAPI. All API translators inherit these methods from BaseAPI. These inherited methods are later overridden based on device specific protocol if needed.

Depending on device protocol, API translators may offer other additional methods described as follows: 

* **getDeviceModel:** gives the model information about the device. This may include model name, model version, manufacturer name, etc.
* **setDeviceStatus:** This is used to send control commands to the device. Depending on the device, one or more parameters of it can be overwritten by the user. Hence, this control command may include any status change requests made to the device, i.e., changing temperature set point in a thermostat or ON/OFF status in a smart plug.
* **identifyDevice:** helps facilitate identifying function in BEMOSS&trade; UI. If an identify command is issued for any device in the BEMOSS&trade; UI, this method is called by the device control agent. Depending on the device, this method sends some control signals to the device to make identifiable changes in the device (like backlight flashing, indicator light flashing, status changes, etc.) This helps to relate devices appeared on BEMOSS&trade; UI with actual hardware devices through inspection of visual changes made.

Out of all the above methods, the getDataFromDevice method can be periodic. This means it can query and receive device data periodically. This ensures that the data are updated.

The agent calls these methods as necessary to get data or send control commands to hardware device. An API developer can write codes within these methods pertaining to the hardware device API. These codes inside API translator methods will be different for different devices based on their APIs, but the API translator structure remains the same for all devices. This ensures that the code remains generic for generic control agents that use these API translators.


[The API translators for the devices supported by BEMOSS&trade; v3.5 can be found here](https://github.com/bemoss/BEMOSS3.5/tree/master/DeviceAPI).

-----------------------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)