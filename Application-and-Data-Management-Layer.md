[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources)>**App** | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)


-------------------------------------

# **Layer 2: BEMOSS&trade; Application and Data Management Layer** #


Applications in the BEMOSS&trade; platform can range from simple business logics where a user just interacts (monitor/control) with the devices to complex business logics where devices having capability to learn over time based on their historical data. There are four applications available in BEMOSS&trade; v3.5 (April 2017 release): lighting scheduler App, plug load scheduler App, illuminance based lighting control App and AC fault detection app.

### **Available Applications in BEMOSS&trade; v3.5** ###


In BEMOSS&trade; v3.5, three scheduler apps and one illuminance-based control are pre-installed.

* **Lighting_scheduler** : App to schedule operation of lighting load controllers (i.e., change brightness and ON/OFF status)

* **Plugload_scheduler** : App to schedule operation of plug load controllers (i.e., change ON/OFF status)

* **Illuminance based lighting control** : App to change light intensity based on ambient lighting conditions (Require both lights and ambient light sensor)
* **AC Fault Detection** : App to detect any abnormal behavior by studying thermostat historical data, notification will be sent once anormaly is detected.


-------------------------

### **BEMOSS&trade; Application Development Guideline** ###




BEMOSS&trade; App development architecture have four essential elements:


### **1. User Interface (UI)**  

BEMOSS&trade; [application main page](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/templates/applications/applications.html) is deployed to facilitate the interaction between the users and BEMOSS. It carries out four activities: initiate App, configure App, start App and delete app. The detail for each activity is explained as follows:

**1.1 Initiate App:** when user choose to start a new application by click on the 'Start New' button on the BEMOSS application main page, the function ['application_add'](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/views.py#L37) will be triggered. As a result, an entry of the corrsponding App is added to the database and the status is updated to 'stopped'.

**1.2 Configure App:** some applications will need to be configured before it can be started. For example, the illumincance based lighting control App will need to know which sensor reading to retrieve to control which light(s). Configuration page varies with each other by App type. When new App is added to BEMOSS, the developer should add corresponding configuration page if necessary.

Examples of configuration page:

* [Illuminance based lighting control](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/templates/applications/illuminance_light_control.html)
* [AC fault detection](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/templates/applications/fault_detection.html)


**1.3 Start App:**  when user choose to start an application after configuration, the ['save_and_start'](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/views.py#L60) function in the views file will take two actions:

* Update corresponding application entry in the database, change the status to 'started'
* Send a message to BEMOSS network agent to start the application agent

**1.4 Remove App:**  when user choose to remove an application by click the X on the application main page, the ['application_remove'](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/views.py#L60) function in the views file will take two actions:

* Delete corresponding application entry in the database
* Send a message to BEMOSS network agent to stop the application agent



### **2. Network Agent**  

Each App is started and stopped by the network agent in BEMOSS 3.5. Since start and stop App is a user behavior, this function is intitiated in the UI. As mentioned before, in the 'save_and_start' and 'application_remove' function in the views file. A message is sent to the IEB by the UI towards the network agent. Using the topic shown as below:

* Topic: **/to/networkagent/status_change/from/ui**

* Message: **{'agent_id': agent_id, 'node': node, 'agent_status': agent_status}**

For starting and stopping the application, the agent_status above will be 'start' and 'stop' respectively. Upon receiving the message, the network agent will execute corresponding VOLTTRON commands to start/stop the application as shown in [this function](https://github.com/bemoss/BEMOSS3.5/blob/master/Agents/NetworkAgent/network/agent.py#L169).





### **3. Application (App)**  

App in BEMOSS&trade; is designed to communicate, monitor, and/or control control agent(s) as well as to integrate with web services (e.g., IFTTT). This is also the main work for introducting a new App. Usually, every App will have its own utility and the logic to implement this. Two main actions used in the App are:

* Monitoring device operation: the App needs to monitor the operation of devices and by analyzing the operation to decide whether further actions are needed. For example: the AC fault detection App will study the historical data and compare the current value with history to further decide whether there is an AC malfunction. To get historical data, the App queries the time series database as shown [here](https://github.com/bemoss/BEMOSS3.5/blob/master/Applications/code/Fault_Detection/fault_detection/agent.py#L137). Similarly, the illuminance based lights control App will obtain the illuminance data from the Postgresql database as shown [here](https://github.com/bemoss/BEMOSS3.5/blob/master/Applications/code/IlluminanceBasedLightingControl/illuminancebasedlightingcontrol/agent.py#L198), to decide whether it is necessary to adjust light(s) brightness.
* Controlling devices: To control devices, the App will start communicating with the control agent using the **[API between App layer and OS layer](https://github.com/bemoss/bemoss_os/wiki/API-APP-OS)**. In order to control a device, the App needs to publish a message with the following topic and content on the IEB.

* Topic: **to/agent_id/update/from/app_id**

* Message content: **{"control parameter": "setting"}**

For example, to change the brightness of a light since the current illuminance is lower than the target value provided by the user, the illuminance-based lighting control App configured to control a light with a agent id = '571a4760189f" needs to publish the following message to IEB.
 
* Topic: **to/571a4760189/update/from/iblc1**

* Message content: **{"brightness": 80.0}**


All applications need to be registered before they can be used, a developer should register the new App once finish the develpment of the App. Registering the App is essentially adding an entry to the application_registered table in the Postgresql database. To do this, please follow the example of registering other applications in [this file](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/run/defaultDB.py#L192).



### **4. Control Agent**  

Upon receiving control message from the App, a Control agent (e.g., lighting agent) changes the setting of a corresponding device (e.g., a Philips Hue light) accordingly by using the **[API between OS layer and Connectivity layer](https://github.com/bemoss/bemoss_os/wiki/API-OS-Connectivity)**. Once the Control agent successfully changes device setting, it replies back to the App by publishing the message with the following topic and content to IEB. 

* Topic: **to/app_id/update_response/from/agent_id**

* Message content: **{"result": "success/failure"}**

For example, once a control agent has changed a light's brightness according to the value provided by the app, the lighting agent (id = '571a4760189f') needs to publish the following message to IEB.
 
* Topic: **to/iblc1/update_response/from/571a4760189f**

* Message content: **{"result": "success"}**

-------------------------

### **BEMOSS&trade; Application Development Steps** ###

The illuminance based lighting control is used as example below.

**Step 1**: Application design: Write the [code](https://github.com/bemoss/BEMOSS3.5/tree/master/Applications/code/IlluminanceBasedLightingControl) for implementing the App's logic and place it under the [Applications folder](https://github.com/bemoss/BEMOSS3.5/tree/master/Applications/code).

**Step 2**: Update the application main page: Add a small description of the application developed on this page, update corresponding [HTML](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/templates/applications/applications.html) file and [Javascript functions](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/static/app_js/applications.js#L98).

**Step 3**: Add individual App configuration page: Add the [HTML](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/webapps/bemoss_applications/templates/applications/illuminance_light_control.html) and [Javascript](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/static/app_js/iblc.js) to let the user to configure and start the App.

**Step 4**: Register the App: [register](https://github.com/bemoss/BEMOSS3.5/blob/master/Web_Server/run/defaultDB.py#L192) the app in the database before it can be used.

Besides the steps mentioned above, other functionalities such as remove application have been taken care by the main framework.

-----------------------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)