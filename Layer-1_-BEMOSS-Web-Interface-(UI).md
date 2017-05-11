[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources)>**UI** | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)

-------------------------------------

# Layer 1: BEMOSS&trade; WEB UI

BEMOSS&trade; User Interface (UI) layer consists of two components: the UI (the web interface) and user management. The web application and user management layer resides in the central server along with the BEMOSS&trade; software. 

## 1.1 Overview of BEMOSS&trade; Web Interface

BEMOSS&trade; web interface has an open architecture and can be expanded to add more pages and functionalities in the future. The web interface uses a collection of open source projects and developed primarily in Python for the server side, and JavaScript and jQuery on the client side (scripting). Open-source tools used to develop BEMOSS&trade; UI include: 

* **Django web framework:** Django  is an open source python web framework and follows the model-view-controller architectural pattern. The web interface is built using this framework. 

* **ZeroMQ:** The BEMOSS&trade; message bus, which is used to send and receive messages and communicate between agents, and UI. ZeroMQ  is used because of its high performance asynchronous messaging library, and its integration with VOLTTRON&trade;, which is another open source tool being used in the Operating System and Framework Layer. 

* **Twitter Bootstrap:** BEMOSS&trade; web interface uses Bootstrap  as its front-end framework. Bootstrap uses HTML and CSS-based design templates for typography, forms and buttons and other interface elements along with optional JavaScript extensions. Bootstrap was chosen because of the responsive design it offers and the ease of design. The responsive design makes the web interface adaptable to a web browser of any dimension, smartphone, tablet or laptop or PC.

* **FontAwesome:** In addition to the CSS and HTML elements offered by Bootstrap, BEMOSS&trade; leverages the iconic font and CSS framework, FontAwesome , for its scalable vector icons for instant and quick customization. It is a supplement to Bootstrap framework and the icons are scalable.

* **jQuery and jQueryUI:** BEMOSS&trade; leverages the rich script collection from jQuery to display  interactive and dynamic data on the web interface.

* **Python:** Python is the base language for the entire BEMOSS&trade; application. Python is a choice as VOLTTRON&trade; platform is built using Python.

* Other web interface open source tools used include weather-icons and gauge.js.

**Server:** The user platform includes a web handler and web socket handler. The web application is hosted using the Tornado web framework written in Python. Having two different handlers allows options for load balancing and other future modifications as necessary.

**Databases:** The metadata is stored in the Relational Database Management System (RDBMS), i.e., PostgreSQL. This database is referred to as bemossdb. This is the database of choice because of the powerful capabilities it has and the various tools that can be added to make it work as per the platform necessities. Time-series data is stored in Apache Cassandra as it is a distributed database that allows data replication. 

## 1.2 User Interface Platform Architecture
![](https://github.com/bemoss/wiki_images/blob/master/UI3.5.png)

BEMOSS&trade; builds on top of Django’s architecture and adds various other application interfaces to provide a robust web platform for users. The Web UI architecture is explained below:

**1.2.1. Web Handler**

The web handler is the web server that allows the HTTP communication with the application. The user accesses BEMOSS&trade; UI via a web browser. The request is processed using the Model-Message-View-Template architecture outlined below: 

* **Models** (describes data): defines the data and interacts with it. It wraps the data access to/from the database using an Object Relational Mapper (ORM). Data validation, data behavior, and data relationships can be modeled in this layer. Models designed in this layer interact with the Cassandra (time-series) database and the PostgreSQL (Metadata) database.

* **Messages** (describes communication with the OS layer): The messages layer is required to send messages to the OS layer for every control input from the user. This layer is also used to receive messages from the OS layer and update the web pages. This layer connects to the Information Exchange Bus (IEB) to send and receive messages to the BEMOSS&trade; OS.

* **Views** (controls what users see): performs the requested action, which typically involves writing/reading to the database. Certain views communicate with the weather station to retrieve current weather information. The view also takes care of sending emails to users when necessary.

* **Templates** (controls how the user sees it): Templates typically return HTML pages. This layer makes presentation-related decisions – how an entity should be displayed on the web page or other document type. The output is typically HTML but may include other document types. 

* **URL Dispatcher**: The URL dispatcher maps the requested URL to a view function and calls it. If caching is enabled, the view function can check to see if a cached version of the page exists and bypass all further steps, thus returning the cached version. 

**1.2.2. Web Socket Handler**
The web socket handler is important to allow push notifications to the user and real-time updates. Typical web applications use the AJAX request/response architecture for asynchronous real time updates. BEMOSS&trade; shows real-time updates. This means that a user should see updates as and when they happen without having to refresh the web page. To achieve this, web sockets are used. The web socket is the primary entry point for asynchronous real-time updates to the web browser. While the initial update and the control requests are navigated through the web handler, the response from the OS layer for every control request is navigated to the UI through the web socket handler.

_The web socket handler has two components: Event handler and a temporary server agent._

* **Event Handlers**: Event handlers are designed to respond to specific events from specific device types. Multiple event handlers exist based on the system load. In most cases, the event handlers are based on device type. For example, all thermostats have a single event handler, which dispatch events to the web sockets listening in on the browser. All plug loads have a single event handler dispatching information to web sockets as and when plug loads receive information. Event Handlers dispatch information to the web browser asynchronously.  

* **Temporary server agent**: Whenever an event handler is created, it will temporarily generate an VOLTTRON™ agent helps to send control message to the core platform through the VIP build-in function, it processes the control request, and responds to the user platform using a control message. The control message may contain the control status information (success/failure). Device status change information is also relayed to the web browser using this agent. The agent receives all messages targeting the user platform, and relays the information to Event Handlers that are listening in to specific events. 

Web sockets present in the browser are actively listening to these events. Once they receive the events, they process the message in the events and take appropriate action. At no point does the web socket send control information to the core platform. It is designed to simply receive information and display it to the end user.

## 1.3 BEMOSS&trade; UI Project Structure 

The BEMOSS&trade; UI web structure is designed to accommodate new applications and ideas to support further open source development. The figure below illustrates the current structure of the BEMOSS&trade; UI project. The base project folder for the web interface is ‘Web_Server’. 

![](https://github.com/bemoss/wiki_images/blob/master/UIstructure.png)

Below, key BEMOSS&trade; UI components are described.

**django_web_server:** All files related to BEMOSS&trade; UI systematic configuration are located in this folder, including *settings.py* and *urls.py*.
* *settings.py:* The settings.py file contains all configurations required for executing the web environment. It is a python file, and therefore allows dynamic configuration of parameters. An example of a configuration is database settings, where the database name and super-user name and password are included. Since the settings.py exposes database names, file permissions are set to the administrator access only. All applications that need to be used as a part of the web server need to be specified in this file. It is also used to add any middlewares and logging configuration. 

* *urls.py:* The URL dispatcher provides a clean design for dispatching URLs. To specify the URL related settings, a Python module called URLConf (URL configuration) is created. This module is also written in python and it maps URL patterns (usually regular expressions) to Python functions. Just like settings.py, URL expressions can be dynamic. The UI platform configures URLs to map page patterns to server callback functions. 

For every URL, a corresponding source function exists, which is mapped and run when the URL is typed into the browser address bar. BEMOSS UI adopts a two-level directory scheme for mapping URL and Python functions. The user-end URL inputs is first categorized and redirected to corresponding application by parent URL dispatcher under this folder. Then, it finds its relationship to specific source function at child urls.py under each app folder. The source function authenticates the user requesting the browser page and then collects necessary information for page display, and forwards it to the HTML page. All query information is gathered as POST information. This allows URLs to be clean and consistent over different views and different users.

A clean URL as used in BEMOSS&trade;:
* http://<host>/thermostats
One example of an unclean URL that provides more information than necessary to the user:
* http://<host>/thermostats?user=abcd&role=tenant&zone=999
For the unclean URL mentioned above, a user can easily change request parameters passed to the application. The system becomes vulnerable with a user being exposed to such information.

**manage.py:** This is a thin wrapper around the framework’s django-admin.py. It takes care of adding the project’s package to the system path, and tells the system where the settings file corresponding to the build is located. 

**Webapps:** All different pages and functional models (e.g., dashboard, login, thermostat, smart plug, etc.) are organized in the form of apps. This is done to have a clear separation of different logical components that make BEMOSS&trade; UI. All different pages have their own model, views, templates, tests, and custom template tag definition classes. Every app under the ‘webapps’ folder is modular and have their own model, view, templates, tests, etc. 
templates: All project templates are located in the ‘templates’ folder. This folder has sub-folders based on different types of web pages that exist. Templates are built using the Object Oriented concept of inheritance, where the common features are built as part of the base.html file. This base.html file contains the information common to all BEMOSS&trade; UI pages, like top and side navigation bars and footer, and provides access to all available pages from any page the user is currently in. Examples of files present in templates folder are ‘thermostat.html’, ‘login.html’, ‘dashboard.html’, etc. These pages are loaded dynamically and allow client-side scripts and views to modify the state of the system and web page dynamically. 

**static:** This folder provides the template, the responsiveness and other entities required to make a successful page. It includes CSS files, JavaScript and jQuery files, images, icons and other styling tools that collectively help bring up the web page successfully to the browser. Its subfolders are a logical separation of the above-mentioned entities.

* *assets:* This folder contains all style elements to display BEMOSS&trade; UI consistently across different pages and platforms.
* *app_js:* This folder contains page-specific scripts that control different elements of the web page.
* *css:* This folder contains all styling elements that control the look and feel of webpages.
* *font:* BEMOSS&trade; UI is responsive and uses a wide variety of font, which suit the responsive environment. Fonts currently used include Font Awesome fonts and Weather Icon fonts for different icons in the web page. 
* *images:* This folder has all images used in HTML pages. 
* *javaScript:*  This folder includes all scripts (open source scripts, custom scripts for BEMOSS&trade; UI theming). Unlike the scripts in bemoss_js folder, the scripts here act as supporting scripts to render the page with all rich elements it provides. It has both JavaScript and jQuery scripts and all related files. 
* *style:* This folder contains all CSS files that are related to the files in the JavaScript folder. This means that it only includes those CSS files that the scripts in JavaScript folder need to produce the rich display on the UI pages.

**_utils:** All supporting files are grouped into the utils package, which provides a single place in the project root to add all common dependencies and middlewares used in the application. 

## 1.4 User Management 

**1.4.1 User Roles**

On login, the user is redirected to a page based on his specific role. The user’s role determines his access areas in the application. BEMOSS&trade; provides three user roles, as described below:

* **Administrator**: The administrator has the highest privileges and complete access to the system and can monitor and control the system without any restrictions. The administrator approves any new user registrations, and assigns zone managers to particular zones. The administrator authorizes new devices. The administrator can schedule devices, setup alarms, and notifications for any registered events in the system. The administrator can also generate reports for further analysis.

* **Zone Manager**: The administrator can assign a user to manage a particular zone in the building (in case of a large building). The zone manager can then control devices within this zone. The zone manager effectively acts as an administrator to the zone. However, the zone manager does not have control over device name modification. This restriction preserves system naming conventions. The zone manager role can be assigned and revoked as per the needs of the building engineer. Once the role is revoked, the zone manager is assigned the tenant role or the administrator role. 

* **Tenant/User**: The tenant is a general user in the building. A tenant can monitor devices but cannot control them. A tenant can request for any change in system or device settings, if needed. This is allowed using a ‘Request Change’ button in device pages. The zone manager or administrator can service this request by either allowing it or rejecting it based on system conditions. Change requests are a way to get user feedback, and registered in the system and processed during analysis.

**1.4.2 Role-oriented Dynamic Page Views**

A role based system provides the flexibility of feedback from tenants as well as decentralized control. A role-oriented system also means that multiple people must be able to login at the same time. Ease of use and flexibility based on user roles should be achieved at the same time.

BEMOSS&trade; checks for access restrictions for a user at every critical point, like a ‘submit’ button or a specific page link. The user is authenticated and authorized for every page load. The page view is modified dynamically based on user permissions. For example, a ‘Request Change’ button is all that is available to a tenant, while a ‘Submit Changes’ button is available to the zone manager or an administrator. The administrator has access to general settings pages, user manager pages, and system status pages while the zone manager and tenants do not get access to these pages. The administrator can also access the alarms and notifications pages, create new alarms, read notification logs, etc. while the zone manager or tenants only receive notifications, if authorized, in the form of a text message or email as per system settings.

The design using the access control API that is developed for this purpose. The database is populated with the user registration and permission information and connected to the UI using controlled database models. Functions like ‘is-active’ and ‘is-authenticated’ are developed to verify if the user that is logging in is an active user and has provided correct credentials. 

**1.4.3 Managing Users in BEMOSS&trade;**

When new users register to the system, their registration is pending approval from the administrator. These requests are reviewed in the ‘Manage Users’ page of the control panel. This page has a list of all active users and users with pending registration requests. The administrator can approve or deny a registration request, view the roles of registered users, and can assign or modified their roles. The figure below shows the manage user page.

![](https://github.com/bemoss/wiki_images/blob/master/ManageUser.png)

**1.4.4 User Registration**

The user registration process creates an inactive user account, which has to be approved by the administrator to make the account active. The registration process requires a username, password preference, an email to associate with the user account, and the person’s name. Other information is optional. 

**1.4.5 User Authorization**
The UI platform ensures that the user is authenticated and authorized to access a page even before it begins processing page load functions. After authentication and at every step in the page load, the platform ensures that only authorized pages are viewed.


## 1.5 Report Generation

Report generation involves collecting information from a variety of sources, consolidating into appropriate tabs and sheets, and generating a report document at the click of a button.

In the current design, reports can be generated for multiple scenarios. The generated reports are stored in a spreadsheet organized sheet-wise for different data points. Reports about the current system status, time-series data collected over time, and schedules can be generated from various locations in the system. For example, from the Network Status pages, the current device status information can be collected and downloaded in the form of a spreadsheet. From the visualizations page, the reports about the time-series data collected for different data points for a device can be downloaded. This can also be filtered by date and time. Device schedule reports can also be generated. 

The following standard report templates are available in the current design:
* Reports on alarms and notification logs
* Reports on system status
* Reports on device schedules
* Reports on time-series data about the system status over different periods of time.

The figure below shows the device status page. On clicking the ‘Export All to Spreadsheet’ button, a file open dialog opens with a default file name asking for user instructions.

![](https://github.com/bemoss/wiki_images/blob/master/Export.png)

The figure below shows an example of device status log file that is exported using the report printing application. Devices are sorted by device type as shown in the sheet name; each new device type is assigned a different sheet thus allowing ease of navigation. 

![](https://github.com/bemoss/wiki_images/blob/master/Export2.png)


## 1.6 Navigation

In the proposed design, an intuitive side bar navigation is provided that gives primary access to all important pages in the system. The navigation bar is organized as follows.

**‘Home’ page:** is the landing page for the users on a successful login. The home page has the option to create a new virtual zone available to the administrator.

**‘Discover New Devices’ pages:** displays a list of supported BEMOSS&trade; devices, only administrator is allowed to select devices to be discovered. Once a device is discovered successfully, it appears on the Discover/Manage page.

**‘Discover/Manage’ pages:** for nodes and devices are visible only to the administrator, and hidden from the zone manager and the tenant. These pages provide the necessary tools to manage devices and nodes once they are discovered. On clicking, it expands to show ‘Nodes’ and ‘Devices’ sub-nodes. The number that appears next to ‘Discover/Manage’ gives the total number of devices waiting for approval. The number beside the sub-nodes, ‘Nodes’ shows all nodes currently online in the system. The number beside the sub-nodes ‘Devices’ shows the newly discovered devices awaiting approval. 

**‘Network Status’ pages:** On clicking, it expands to show ‘Node Status’ and ‘Device Status’ sub-nodes. These nodes show the status information (online/offline) of the nodes and devices approved in the system.

**‘Manage Users’ sidebar tab:** is available to the administrator who has permissions to approve or deny a user registration request, modify user permissions and roles. 

**‘Alarms and Notifications’ tab:** is used to set alert events and check for notifications. On clicking, it expands to show ‘Alarm Settings’ and ‘Notifications’ sub-nodes.

**‘Miscellaneous Settings’ tab:** available on the side bar is a quick way to navigate to the system settings, where general settings including managing zip code of the building location, holidays.

Then, the sidebar lists **different BEMOSS nodes** available in the system starting with the core. Within these node headers, the ‘View all’ device takes the user to the dashboard that consists of all devices that the zone is equipped to manage. Different devices are also listed with the corresponding pages in child nodes. The number beside each node on the left navigation bar tab shows the total number of devices that are managed by the respective BEMOSS&trade; node.

The last item in the side bar is the **‘Log Out’** tab, clicking on which closes the current user session and performs logout. 

The side bar thus serves as the one-stop location for accessing all important system features and navigate intuitively, without having to jump from parent to child pages to navigate. This intuitive navigation system also provides appropriate and intuitive icons to help a user navigate through the system.

The side navigation bar is role-centric, and only if the user is an administrator, all features are visible. Otherwise, only a limited number of features and functionalities are made available to the user.

A screen capture of the side navigation bar is shown in the figure below (left). This is the side bar view when all sub nodes are closed. The BEMOSS&trade; core opens to show the sub-nodes as shown in the figure below (right). Clicking ‘View all Devices’ opens up the dashboard page for this core, displaying all devices present in the core grouped by device type. The total number of devices controlled by the core is shown at the top, and the number next to each device type shows the number of each device type available for monitoring/control in the BEMOSS&trade; core. 

![](https://github.com/bemoss/wiki_images/blob/master/Navigation.png)

For every device type, the collapsed node shows the list of all devices listed using device nicknames. Each of these devices has three sub-nodes – ‘Monitor and Control’, ‘Schedule’ and ‘Past Usage Statistics’. 

-----------------------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)