[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started)>**Wattstopper** | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)

-------------------------------------
## **WattStopper LMRC-212, LMPL-201 and LMLS-400** ##


BEMOSS&trade; 3.5 has been tested with WattStopper lighting load controller LMRC-212, plug load controller LMPL-201 and digital photosensor LMLS-400 via BACnet communication through the WattStopper BACnet gateway LMBC-300 and a Contemporary Controls BASrouter. WattStopper products use a proprietary protocol for communication between themselves, and LMBC-300 works as a gateway to access the devices through BACnet MS/TP. The Contemporary Controls BASrouter acts as a gateway for BACnet MS/TP to BACnet IP communication. BEMOSS&trade; communicates via BACnet IP. Therefore, this setup requires:


![WattStopper_Photo.png](https://github.com/bemoss/wiki_images/blob/master/WattStopper_Photo.png)


References:

* Company Website: http://www.wattstopper.com/

* WattStopper Products Installation Guides and resources: http://www.wattstopper.com/resources/download-center/installation-instructions.aspx?resourceid=5fc4914c-b13e-492d-bd2e-82cb5d97b3d7#.VvxDMkfG8b4

* BASrouter resources: http://www.ccontrols.com/basautomation/basrouter.php


-------------------------------------

### **Hardware Connection** ###

This wiki guide assumes that the electrical wiring connections between WattStopper controller and the loads have been made. This means that the LMRC-212 has been connected with the dimmer lighting circuits and the 0-10V dc dimmer signal from LMRC-212 has been connected to the 0-10V input of the dimmers. Similarly, if LMPL-201 is being used, then electrical connections have been made between LMPL-201 and the plugloads. For further details, please check the quick start installation guides for LMRC-212, LMPL-201 and LMLS-400. This guide focuses on the communication and configuration parts.

Step 1: Please connect ethernet cables between the Wattstopper devices that need to be on the same proprietary network. Please make sure that all devices are connected to each other, either directly or through another device(s). At least one RJ-45 connection on one of the devices need to be remain unused. Use that port to connect an ethernet cable to the LMBC-300. This puts the LMBC-300 on the WattStopper network.

Step 2: LMBC-300 also needs to be on the BACnet MS/TP network. For this, make 3-wire RS-485 connection between LMBC-300 and the BASrouter. There can also be other BACnet MS/TP devices connected to the same BASrouter.

Step 3: Finally, the BASrouter needs to connect to the BACnet IP network. Therefore, connect an ethernet cable between BASrouter and the local area network (router/building network/computer).

The setup should look like this:

![WattStopper_BACnet_connection.png](https://github.com/bemoss/wiki_images/blob/master/WattStopper_BACnet_connection.png)

Step 4: Make sure the power input to WattStopper devices and a 24 VAC input to the BASrouter has been connected.

If all hardware connections are correct, please go to the configuration steps for the next course of action.


-------------------------------------

### **Configuration Steps** ###

1) After connection, when the WattStopper devices are powered for the first time, they will auto configure themselves and with the LMBC-300 and the proprietary communication should be established and active. If the lighting or plugload circuits are not properly configured, please follow the quick installation guides for configurating LMRC-212, LMPL-201 and LMLS-400.

2) Next step is to make sure the BACnet network is properly configured. If you are using the BASrouter for the first time, it should have its default IP settings. If not, please follow the BASrouter manual to reset it to default IP.

3) The default IP on the BASrouter is: 192.168.92.68. To access the internal web server for settings of the BASrouter, we need to connect a computer to its same subnet. To do this, first change the IP and subnet mask on your computer's IPv4 properties of your ethernet network controller to the same subnet as BASrouter:

![WattStopper_step3.png](https://github.com/bemoss/wiki_images/blob/master/WattStopper_step3.PNG)

4) Now connect your computer to the BASrouter via an ethernet cable. If the ethernet LED light on the BASrouter is blinking, that means it can now communicate with your computer.

5) Go to a browser in your computer and type the IP address of the BASrouter: 192.168.92.68. If asked for username and password, use 'admin' (without quotation marks) for both. Now it should show the settings page of the BASrouter.

![BASrouter_setup.png](https://github.com/bemoss/wiki_images/blob/master/BASrouter_setup.PNG)

6) We need to make two changes on this settings page. First, the MS/TP baud rate has to be the same as the baud rate of WattStopper LMBC-300. The default baud rate on LMBC-300 is 38400. This can be changed using the WattStopper LMCS-100 software. For now, let's work with the default one. Make sure that the MSTP baud rate on the BASrouter is also 38400. If not, change it to 38400 and save changes. If the baud rates on LMBC-300 and BASrouter are the same, and the RS-485 connections are correct, they should start communicating properly. This is indicated by rapid blinking of red and green LED lights on LMBC-300 and blinking of green MSTP LED light on BASrouter. If not, recheck the settings and connection.

7) Now we need to configure the ethernet network settings of the BASrouter. BASrouter does not offer a DHCP client service, hence, we need to set static IP on it. Configure an assigned static IP for the BASrouter on your local area network (router/building network) and set this IP address with proper subnet mask on the BASrouter. After you save changes, you may not be able to connect to BASrouter from your computer, because your computer still has the initial IP setting.

8) Now disconnect your computer from the BASrouter and connect an ethernet cable between BASrouter and your local network router. If the ethernet LED start blinking, it has properly connected to your local network. To test, you can connect your computer to your local network using proper IP settings, and then, if you open your browser and type the newly set IP address of the BASrouter, you should be able to access its settings page.


**Congratulations! Now you have successfully set up your WattStopper devices to connect to your local network. If BEMOSS&trade; is connected to the same network, it can now access the WattStopper devices via BACnet.**


---------------------------


[ [Back to Installation Guide] ](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) 