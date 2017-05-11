[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources)>**App** | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)


-------------------------------------

# **Layer 2: BEMOSS&trade; Application and Data Management Layer** #


Applications in the BEMOSS&trade; platform can range from simple business logics where a user just interacts (monitor/control) with the devices to complex business logics where devices having capability to learn over time based on their historical data. There are four applications available in BEMOSS&trade; v3.5 (April 2017 release): thermostat scheduler App, lighting scheduler App, plug load scheduler App and Illuminance based control App.

### **Available Applications in BEMOSS&trade; v3.5** ###


In BEMOSS&trade; v3.5, three scheduler apps and one illuminance-based control are pre-installed.

* **thermostat_scheduler** : App to schedule thermostat operation (i.e., change mode and temperature set point)

* **lighting_scheduler** : App to schedule operation of lighting load controllers (i.e., change brightness and ON/OFF status)

* **plugload_scheduler** : App to schedule operation of plug load controllers (i.e., change ON/OFF status)

* **Illuminance_control** : App to change light intensity based on ambient lighting conditions


-------------------------

### **BEMOSS&trade; Application Development Guideline** ###




BEMOSS&trade; App development architecture is illustrated below. 

![Screen Shot 2014-09-05 at 6.06.51 PM.png](https://github.com/bemoss/wiki_images/blob/master/1914459532-Screen%20Shot%202014-09-05%20at%206.06.51%20PM.png)


BEMOSS&trade; App development architecture have five essential elements:


### **1) User Interface (UI)**  

BEMOSS&trade; UI is deployed to carry out three activities: activate App, disable App and update new App setting. The detail for each activity is explained as follows:

*1.1 Activate App:* in order to activate App a message with the following topic and content should be published on the Information Exchange Bus (IEB). This message will be picked up by the APPLauncher Agent residing in the BEMOSS&trade; OS layer to start the requested App. 

* Topic: **/ui/appLauncher/AppName/agentid/launch**

* Message content: **{"auth_token": "Token to grant access to App"}**

For example, to launch the thermostat scheduler App for a thermostat with an agentid = '1TH571a4760189f", a user needs to interact with UI, and the UI will activate this App by publishing the following message to the IEB.
 
* Topic: **/ui/appLauncher/thermostat_scheduler/1TH571a4760189f/launch**

* Message content: **{"auth_token": "bemoss"}**



*1.2 Disable App:* in order to disable App, a message with the following topic and content should be published on IEB. This message will be picked up by the APPLauncher Agent residing in the BEMOSS&trade; OS layer to disable the specific App. 

* Topic: **/ui/appLauncher/AppName/agentid/disable**

* Message content: **{"auth_token": "Token to grant access to App"}**

For example, to disable the thermostat scheduler App for a thermostat with an agentid = '1TH571a4760189f", UI wishing to disable this App need to publish the following message to the IEB.
 
* Topic: **/ui/appLauncher/thermostat_scheduler/1TH571a4760189f/disable**

* Message content: **{"auth_token": "bemoss"}**



*1.3 Update App setting:*  in order to update App setting, a message with the following topic and content should be published on IEB. This message will be picked up by the APPLauncher Agent residing in the BEMOSS&trade; OS layer to update setting (e.g., change schedule of a thermostat) of the requested App. 

* Topic: **/ui/app/AppName/agentid/update**

* Message content: **{"auth_token": "Token to grant access to App", "path": "path to the App setting file (JSON format)"}**

For example, to update the thermostat scheduler App for a thermostat with an agentid = '1TH571a4760189f", UI wishing to update this App need to publish the following message to the IEB.
 
* Topic: **/ui/app/thermostat_scheduler/1TH571a4760189f/update**

* Message content: **{"auth_token": "bemoss", "path": "/home/kwarodom/workspace/bemoss_web_ui/resources/scheduler_data/thermostat/1TH571a4760189f_schedule.json"}

**Examples of setting files (in JSON format) for each type of device are given as follows:**

* [Thermostat schedule (JSON)](https://github.com/bemoss/bemoss_os/blob/master/bemoss/Applications/settings/thermostatschedule.launch.json)

* [Lighting Schedule (JSON)](https://github.com/bemoss/bemoss_os/blob/master/bemoss/Applications/settings/lightingschedule.launch.json)

* [Plug load schedule (JSON)](https://github.com/bemoss/bemoss_os/blob/master/bemoss/Applications/settings/plugloadschedule.launch.json)



### **2) AppLauncher Agent**  

Each App is required to be registered with the APPLauncher agent so that it can be launched once a user activates App to use. In addition, when a user would like to disable the running App, AppLauncher can also disable that App. 

*2.1 Activate App:* upon receiving a launch message from the UI, the AppLaucher agent looks up the database (the application_registered table) whether the requested App (AppName) is validated, registered, and installed. Then it looks whether the requested agent (agentid) is available and running by checking with the Platform Agent. Finally, it checks whether the provided auth_token is valid to launch the requested App. If these conditions are satisfied, the AppLauncher agent launches the requested App providing AppName and agentid. The recently launched App will start to communicate, monitor, and/or control the control agent (e.g. thermostat agent, plugload agent, or lighting agent) using the **[API between App layer and OS layer](https://github.com/bemoss/bemoss_os/wiki/API-APP-OS)**. Once the AppLauncher finishes launching the requested App, it replies to the UI by sending back the following message: 

* Topic: **/appLauncher/ui/AppName/agentid/launch/response**

* Message content: **{"result": "success/failure"}**

For example, to launch the thermostat scheduler App for a thermostat with an agentid = '1TH571a4760189f", after successfully launching the App, AppLauncher will publish the following message to IEB.
 
* Topic: **/appLauncher/ui/thermostat_scheduler/1TH571a4760189f/launch/response**

* Message content: **{"result": "success"}**



*2.2 Disable App:* upon receiving a disable message from the UI, AppLaucher agent looks up the database (the application_registered table) whether the requested App (AppName) is validated, registered, and installed. Then it looks whether the requested agent (agentid) is available and running by checking with the Platform Agent. Finally, it checks whether the provided auth_token is valid to disable the requested App. If these conditions are satisfied, the AppLauncher agent will disable the requested App providing AppName and agentid. Once the AppLauncher finishes disabling the requested App, it replies to the UI by sending back the following message: 

* Topic: **/appLauncher/ui/AppName/agentid/disable/response**

* Message content: **{"result": "success/failure"}**

For example, to disable the thermostat scheduler App for a thermostat with an agentid = '1TH571a4760189f", after successfully disabling the App, AppLauncher will publish the following message to IEB.
 
* Topic: **/appLauncher/ui/thermostat_scheduler/1TH571a4760189f/disable/response**

* Message content: **{"result": "success"}**



### **3. Application (App)**  

App in BEMOSS&trade; is designed to communicate, monitor, and/or control control agent(s) as well as to integrate with web services (e.g., IFTTT). After the App is successfully launched by the AppLauncher agent, the App will start communicating with the control agent using the **[API between App layer and OS layer](https://github.com/bemoss/bemoss_os/wiki/API-APP-OS)**. In order to control a device, the App needs to publish a message with the following topic and content on the IEB.

* Topic: **/app/agent/AppName/agentid/update/**

* Message content: **{"control parameter": "setting"}**

For example, to change a mode and temperature set point of a thermostat according to the schedule provided by the user, the thermostat scheduler App for a thermostat with a thermostat agent id = '1TH571a4760189f" needs to publish the following message to IEB.
 
* Topic: **/app/agent/thermostat_scheduler/1TH571a4760189f/update/**

* Message content: **{"mode": "COOL", "setpoint": "72"}**

The figure below depicts the tree structure of App components:

![Screen Shot 2014-09-05 at 6.09.57 PM.png](https://github.com/bemoss/wiki_images/blob/master/2235852488-Screen%20Shot%202014-09-05%20at%206.09.57%20PM.png)



### **4. Control Agent**  

Upon receiving control message from the App, a Control agent (e.g., thermostat agent) changes the setting of a corresponding device (e.g., a 3M50 thermostat) accordingly by using the **[API between OS layer and Connectivity layer](https://github.com/bemoss/bemoss_os/wiki/API-OS-Connectivity)**. Once the Control agent successfully changes device setting, it replies back to the App by publishing the message with the following topic and content to IEB. 

* Topic: **/agent/app/AppName/agentid/update/response**

* Message content: **{"result": "success/failure"}**

For example, once a Control agent has already changed a thermostat's mode and temperature set point according to the schedule provided by the user, the thermostat agent (id = '1TH571a4760189f') needs to publish the following message to IEB.
 
* Topic: **/agent/app/thermostat_scheduler/1TH571a4760189f/update/response**

* Message content: **{"result": "success"}**


-----------------------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)