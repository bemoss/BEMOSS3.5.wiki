[ [Back to Installation Guide] ](https://github.com/bemoss/bemoss_os/wiki/BEMOSS-Installation-Guide) 


## **BEMOSS V2.0 installation for Users** ##

This release of BEMOSS is **"BEMOSS V2.0"**, which supports  [thermostats that use a Wi-Fi USNAP module (CT30 and CT50)](http://store.radiothermostat.com/), [Philips Hues](http://www.meethue.com/), and [WeMo switch](http://www.belkin.com/us/F7C027-Belkin/p/P-F7C027/), [WeMo Insight switch](http://www.belkin.com/us/F7C029-Belkin/p/P-F7C029/), [WeMO Light switch](http://www.belkin.com/us/F7C030-Belkin/p/P-F7C030/), [HVAC Rooftop units(Prolon M1000)](http://www.prolon.net/product/16-rooftop-m1000.html) and [HVAC VAV controller(Prolon)](http://www.prolon.net/uploads/VC1000%20Controller%20Hardware%20Guide.pdf).

--------------------------------------
**To set up the devices, please follow the instructions below.**

* [Set up Wi-Fi USNAP module (CT30 and CT50)](https://github.com/bemoss/bemoss_os/wiki/Set-up-RadioThermostat)

* [Set up Philips Hue](https://github.com/bemoss/bemoss_os/wiki/Set-up-Philips-Hue)

* [Set up WeMo smart plugs](https://github.com/bemoss/bemoss_os/wiki/Set-up-WeMo)

--------------------------------------
### **1. Download BEMOSS V2.0** ###
The Image file of the BEMOSS V2.0 can be downloaded by clicking this [link](https://docs.google.com/a/vt.edu/uc?id=0B3W96LzKN93KT2pIQ2VURTlqTnM&export=download).

### **2. Download, install and configure VirtualBox** ###

### ** Download/install VirtualBox **  

* Go to https://www.virtualbox.org/wiki/Download_Old_Builds_4_3

![Screen Shot 2014-08-20 at 8.46.57 PM.png](https://github.com/bemoss/wiki_images/blob/master/762609597-Screen%20Shot%202014-08-20%20at%208.46.57%20PM.png)

* Choose VirtualBox for your OS

To install on Windows choose: **Windows hosts** -> x86/AMD64

To install on Mac choose:     **OS X hosts** -> Intel Macs

* After the installation file is downloaded, run and install the VirtualBox software.

**Note:** If the following error occurs "Error relaunching VirtualBox VM process: 5", please refer to this **[troubleshooting page](https://github.com/bemoss/bemoss_os/wiki/Troubleshooting)**.


### ** Configure Virtual Machine** ###

After VirtualBox is installed and the Linux Ubuntu image has been downloaded, the virtual machine can be run and configured. The steps below describe Virtual Machine set up on a Mac host, which is the same as the set up on a PC host.

* Start VirtualBox and click "New" icon on the top left as shown below.

![screenshot 2015-03-26 13 58 54](https://cloud.githubusercontent.com/assets/2181490/6853472/bf51443e-d3c1-11e4-831f-a8aeadaccd46.png)

* Configure the name and operating system. Note that Ubuntu 64 bit was downloaded, therefore the 64 bit option was selected as shown below.

![screenshot 2015-03-26 14 04 56](https://cloud.githubusercontent.com/assets/2181490/6853445/98275da8-d3c1-11e4-955a-1e1ec2e0d4ce.png)


* Choose the amount of memory. This memory will be unavailable while running the virtual machine. Note: a computer with 4 GB of RAM can probably allocate 1 GB for running the virtual machine.

![screenshot 2015-03-26 14 11 05](https://cloud.githubusercontent.com/assets/2181490/6853503/fb49044a-d3c1-11e4-9aec-943904e054fe.png)

* Select 'Use an existing virtual hard drive file', then browse to the downloaded 'bemoss.vdi' file and click 'create'.

![screenshot 2015-03-26 14 13 41](https://cloud.githubusercontent.com/assets/2181490/6853564/540699bc-d3c2-11e4-83e1-966a4d0af6a7.png)

* Click "Setting" and "Display". Choose monitor count = 1. Increase video memory to 128MB and check "Enable 3D Acceleration" box.

![2165958240-Screen Shot 2014-08-21 at 10.41.24 AM copy.png](https://github.com/bemoss/wiki_images/blob/master/1825071272-2165958240-Screen%20Shot%202014-08-21%20at%2010.41.24%20AM%20copy.png)

* Select 'start' to run BEMOSS V2.0

![screenshot 2015-03-26 14 16 08](https://cloud.githubusercontent.com/assets/2181490/6853657/cf0e0c4e-d3c2-11e4-97ee-f3107ed3ffd5.png)


* Once BEMOSS V2.0 is run successfully, you should be able to see this screen.

![screenshot 2015-03-26 14 18 09](https://cloud.githubusercontent.com/assets/2181490/6853700/09a675e4-d3c3-11e4-81c3-4cb19cc605d4.png)


### **3) Configure the Postgresql database** ###


* Please follow [this instruction](https://github.com/bemoss/bemoss_gui/wiki/Post-Installation-Configuration) to configure your Postgresql database.

--------------------------

### **4) Run BEMOSS V2.0 Operating System** ###

Two options are provided to run BEMOSS Lite. Option 1 is to run BEMOSS V2.0 from Linux terminal. Option 2 is to run BEMOSS V2.0 with BEMOSS GUI. Both options can help you start BEMOSS.

### **Option 1) Run BEMOSS V2.0 from Linux terminal** ###

**To run BEMOSS V2.0**, open a Terminal window, then go to '**~/workspace/bemoss_os**' folder, run the shell script file '**runBEMOSS.sh**' by entering the following command at the terminal.

 
```
>> cd ~/workspace/bemoss_os
>> sudo chmod +x runBEMOSS.sh
>> sudo ./runBEMOSS.sh
```
During this step, you may be asked to enter the sudo password, please type **'bemoss'**

After running BEMOSS auto-run file, a terminal window will appear with multiple tabs. Please keep them open to allow BEMOSS to operate. Please note down the IP address as shown in the picture below. This IP address will be used to access BEMOSS UI described in Step 5.


![Screen Shot 2014-09-01 at 9.37.13 PM.png](https://github.com/bemoss/wiki_images/blob/master/185541832-Screen%20Shot%202014-09-01%20at%209.37.13%20PM.png)


### **Option 2) Run BEMOSS V2.0 from BEMOSS GUI** ###

- Step 1: Start BEMOSS GUI by execute the 'startBEMOSS_GUI.sh', Detail available at Step 1~3 in [this page](https://github.com/bemoss/bemoss_gui/wiki/Install-BEMOSS-from-GUI).
- Step 2: Click __Run BEMOSS__ button to start BEMOSS.

----------------------------

### **Now At the web browser, go to http://ipaddress:8000/**

You should see this page once you type: http://**ipaddress**:8000/ in your web browser (Replace **ipaddress** with the IP address of your machine). 

![Screen Shot 2015-02-14 at 2.55.37 PM.png](https://github.com/bemoss/wiki_images/blob/master/3004557847-Screen%20Shot%202015-02-14%20at%202.55.37%20PM.png)


**Enter the username/password that you specified in Step 1**

In this case, your username/password is '**admin/admin**'. Once logged-in, you should see the BEMOSS dashboard with hardware devices in your building. Now, you are ready to monitor and control your hardware devices from the BEMOSS UI.

![Screen Shot 2015-02-14 at 6.27.44 PM.png](https://github.com/bemoss/wiki_images/blob/master/2166309795-Screen%20Shot%202015-02-14%20at%206.27.44%20PM.png)

------------------------

### **Stop BEMOSS** ###

In case, you want to **stop BEMOSS**, please run the shell script file '**stopBEMOSS.sh**'  by entering the following command at the terminal.

 
```
>> cd ~/workspace/bemoss_os
>> sudo chmod +x stopBEMOSS.sh
>> sudo ./stopBEMOSS.sh
```

---------------------------


[ [Back to Installation Guide] ](https://github.com/bemoss/bemoss_os/wiki/Installation-Guide) 