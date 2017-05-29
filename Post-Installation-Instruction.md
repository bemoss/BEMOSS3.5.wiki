[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------

# Post Installation Instruction

Hang on there! Just one last step!<br>

To make sure BEMOSS&trade; can reach to the database, the database needs to be configured. Please follow the steps below to configure Postgresql database.

# Step 1 - Start BEMOSS&trade; Launcher Wizard
If you forget about how to start the BEMOSS&trade; Launcher Wizard, please review it on [this page](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-from-the-Wizard).

# Step 2 - Open Configure File
Click the __Advanced Setting__ button on the BEMOSS&trade; Launcher Wizard Main Panel, the advanced settings panel will appear. Click the second tab, which shows __Database__, you will see a panel like the picture below. Click the __Open Configure File__ button, two Postgresql configure files will be open automatically. <br>
<img src="https://github.com/bemoss/wiki_images/blob/10692f7178850cd0ebd6e1cafdc1709e2f633ec1/advancedsetting.PNG" width="600">
<br>
System password will be asked, just type in your Ubuntu password and click __confirm__<br>
<img src="https://github.com/bemoss/wiki_images/blob/28c65a1be55ee11fcee71d52bd1f62f535fcf78a/openconfigurefile.PNG" width="600">

Trouble-shooting: If you do not have both configure files open, it is highly possible your system does not have 'gedit' and 'leafpad', which are two common text editors in the Ubuntu system. To solve the problem, open a terminal and type one of the following codes:<br>
`$ sudo apt-get install gedit`<br>
`$ sudo apt-get install leafpad`<br>
After you install either gedit or leafpad, click the Open Configure File button again.<br>
This is how configure files look like in our test system (Yours may be different)<br>


<img src="https://github.com/bemoss/wiki_images/blob/28c65a1be55ee11fcee71d52bd1f62f535fcf78a/configurefile.PNG" width="600">

# Step 3 - Modify Configure Files
Both of the configure files should be updated using the following steps:<br>

__1. postgresql.conf__:<br>
Please find __line 59__, __delete the # symbol at the beginning of line__, replace 'localhost' into a star mark '*', as shown below.<br>

Change from:<br>
`#listen_addresses = 'localhost'		# what IP address(es) to listen on;`<br>
To:<br>
`listen_addresses = '*'		# what IP address(es) to listen on;` <br>

__2. pg_hba.conf__:<br>
*Situation 1*: If you only plan to run a __single BEMOSS&trade;__ platform<br>
Find the __line 92__, copy it and paste it as __line 93__, then change the IP of __line 93__ from '127.0.0.1' to your local IP. For example, if your IP address is '192.168.10.62', please make the change below.<br>
Change from:<br>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
To:<br>
<a name="case2"></a>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
host    all             all             192.168.10.62/32        md5
```
*Situation 2*: If you plan to run multiple BEMOSS&trade; platforms; as __Core-node structure__<br>
Similar to Situation 1, please make the change below:<br>
Change from:<br>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
To:<br>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
host    all             all             192.168.10.1/24        md5
```

This will allow your BEMOSS&trade; node(s), using other IP address inside the subnet(from 192.168.10.1 to 192.168.10.255), to access your BEMOSS&trade; core's Postgresql database.<br>
<br>
__Please notice:__<br>
If your IP does not start with '192.168.10', you should follow your own IP for the configuration. To be even more specific: if your IP address is '192.168.x.y', during the above mentioned configuration, add '192.168.x.y/32' and '192.168.x.1/24' respectively for situations 1 and 2.

<br>
Make sure your changes are saved, then close these configure files.

# Step 4 - Configure Multinode_data Json File
Open the multinode_data.json file inside your BEMOSS&trade; main folder, as highlighted in the picture below. <br>
<img src="https://github.com/bemoss/wiki_images/blob/f742abdfa7b0e8e2562cf96f4bb593ca6d9bfcc8/multinode.PNG" width="600">

By typing `$ gedit #your_bemoss_main_folder_path/multinode_data.json` in terminal under home directory, please remember to replace #your_bemoss_main_folder_path in your bemoss main folder directory.<br>
<img src="https://github.com/bemoss/wiki_images/blob/f742abdfa7b0e8e2562cf96f4bb593ca6d9bfcc8/openjson.PNG" width="600">

Change the ip (highlighted in yellow) inside "address" line into your system's ip address, as shown below. <br>
<img src="https://github.com/bemoss/wiki_images/blob/393d675dd77d975c343a128823bc0d4bb7611667/jsonop.PNG" width="600">

# Step 5 - Configure WattStopper Bacnet Device
Open the "wattstopper_config.csv" located in DeviceAPI/Bacnetdata folder, as shown below.
<img src="https://github.com/bemoss/wiki_images/blob/442e4cbc6f9fc69db030d445b89132d0fa17a119/modbusandwattstoper.PNG" width="600"><br>

A Wattstopper controller can be configured with any number of devices. Assign a unique number preferably serially to each device in the network and fill the Device Number column such that each wattstopper device to be discovered by BEMOSS&trade is addressed; system according to the following instruction.<br>

<img src="https://github.com/bemoss/wiki_images/blob/442e4cbc6f9fc69db030d445b89132d0fa17a119/wattstopper.PNG" width="600"><br>
Presently, BEMOSS&trade; supports LMLS-400(Light sensor), LMRC-211(Lighting load), LMPL-201(Wattstopper plug load) models. Hence, entry can be any of the devices. Hence, corresponding to each Device add readable properties as reference points. In the case of the Lighting load, readable properties are DIMMER and VOLTAGE, whereas in the case of Plug load readable properties are named RELAY and in the case of Light sensor readable point is named ILLUMINATION. Hence, the excel file has rows equal to the number of points the device has. Finally, update the index as per the object list which is generated for the watt stopper. 
# Step 6 - Configure Modbus Device
Open the "modbus_devices.csv" file located in DeviceAPI.device_details folder, as shown below.
<img src="https://github.com/bemoss/wiki_images/blob/b0846c899b60f20320a1daddce6569be331159d2/wattstopperandmodbus.PNG" width="600"><br>
Fill in the Slave_id, ModelName, VendorName and MacAddress columns according to the following instruction.<br>
<img src="https://github.com/bemoss/wiki_images/blob/442e4cbc6f9fc69db030d445b89132d0fa17a119/modbus.PNG" width="600"><br>

Any Modbus slave device within the network is assigned a unique slave ID which is configured using DIP Switches or vendor specific configure pages. Slave_id column should have slave IDs of the devices present in the network. ModelName, VendorName and MacAddress are device specific details of the mentioned slave id. These are typically the model, vendor, mac details of the device which can be any string of characters.BEMOSS&trade; requires model name and mac address to be unique for each entry. Mac address can be any unique number which appears to be specific to the device such as serial number or product number found labelled on top of the device. This can be any value but should be unique.<br>

# Step 7 - Reboot system & Finish
Now, you are almost there! Please reboot your system again for database to reconfigure itself, before complete the BEMOSS&trade; installation!
<br>
After the system restart, please go to [Get started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) to see how to start using BEMOSS&trade;!

-------------------------------------

[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)