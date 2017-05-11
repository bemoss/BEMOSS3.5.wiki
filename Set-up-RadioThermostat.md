[Home](https://github.com/bemoss/BEMOSS3.5/wiki) | [Installation Guide](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started)>**CT30/50** | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team) | [FAQ](https://github.com/bemoss/BEMOSS3.5/wiki/FAQ)

-------------------------------------
## **Wi-Fi Thermostat** ##
-------------------------------------


BEMOSS&trade; 3.5 works with CT30/CT50 USNAP Wi-Fi enabled thermostat. To set up the thermostat, we need the following hardware devices: (a) a CT30/CT50 thermostat, (b) a 24V AC adaptor, and (c) a Wi-Fi USNAP module.

![Screen Shot 2014-08-24 at 4.30.36 PM.png](https://github.com/bemoss/wiki_images/blob/master/1573194391-Screen%20Shot%202014-08-24%20at%204.30.36%20PM.png)


References:

* Company Website: http://www.radiothermostat.com/

* Installation Guide: http://www.radiothermostat.com/documents/1014-009-001_RT50_IBIE_v0.1_18may14.pdf 

* Operation Guide: http://www.radiothermostat.com/documents/1014-011-001_RT50_IBOE_v0.1_18may14.pdf 


-------------------------------------

### **Configuration Steps** ###

1) Plug in the adaptor.

2) Power off the thermostat.

3) Insert the radio module in either slot on the back of the thermostat.

4) Power up the thermostat. 

5) Check if the Wi-Fi network is ON and if the device is located within Wi-Fi range.

6) In your PC, open Wi-Fi settings, find the thermostat network (Thermostat-22-31-DE) and connect to that network.

![Screen Shot 2014-08-24 at 4.36.29 PM.png](https://github.com/bemoss/wiki_images/blob/master/3642759635-Screen%20Shot%202014-08-24%20at%204.36.29%20PM.png)

7) Check your IP address by using ifconfig in the terminal. You should see 192.168.10.x (x can be any number). 

8) Open a web browser, and enter the address 192.168.10.1.

9) Click “Scan Wireless Networks”.

![Screen Shot 2014-08-24 at 4.38.40 PM.png](https://github.com/bemoss/wiki_images/blob/master/247778063-Screen%20Shot%202014-08-24%20at%204.38.40%20PM.png)

10) Select your local wireless network that you would like to use for connecting devices to BEMOSS Lite.

![Screen Shot 2014-08-24 at 4.40.06 PM.png](https://github.com/bemoss/wiki_images/blob/master/1290472722-Screen%20Shot%202014-08-24%20at%204.40.06%20PM.png)

11) Enter your Password for your wireless network, and press the next button.

![Screen Shot 2014-08-24 at 4.40.32 PM.png](https://github.com/bemoss/wiki_images/blob/master/3530760765-Screen%20Shot%202014-08-24%20at%204.40.32%20PM.png)

12) Find your 5 digit PIN look at the top left hand corner of your thermostat. 

![Screen Shot 2014-08-24 at 4.41.20 PM.png](https://github.com/bemoss/wiki_images/blob/master/4217808725-Screen%20Shot%202014-08-24%20at%204.41.20%20PM.png)

13) Enter this PIN into the "Pin" text box. Click "Next". 

![Screen Shot 2014-08-24 at 4.40.58 PM.png](https://github.com/bemoss/wiki_images/blob/master/3154147521-Screen%20Shot%202014-08-24%20at%204.40.58%20PM.png)

The Wi-Fi thermostat will now attempt to join your home network. If this is successful the green light on the thermostat will start to blink. You will see the confirmation page as shown below.

![Screen Shot 2014-08-24 at 4.44.00 PM.png](https://github.com/bemoss/wiki_images/blob/master/17177373-Screen%20Shot%202014-08-24%20at%204.44.00%20PM.png)

14) The last digits of the thermostat’s IP address will be displayed on the top left corner of the thermostat screen. 

![Screen Shot 2014-08-24 at 4.44.38 PM.png](https://github.com/bemoss/wiki_images/blob/master/1728137812-Screen%20Shot%202014-08-24%20at%204.44.38%20PM.png)


In this case the IP address of the thermostat is x.x.x.102. (x.x.x. is the your local IP network ). You can see the “102” on the screen. 

**Note:** Please take a note of this number. You can check thermostat parameters (e.g., current temperature, set points, etc.) by typing: x.x.x.102/tstat on your web browser. 

15) Configure your PC to connect to your local network (instead of the thermostat network which your PC currently connects - performed in Step 6). 

**Congratulations! Now you have successfully set up your Wi-Fi thermostat to connect to your Wi-Fi network.**


**Note:** To reset the thermostat, press the reset button of the thermostat. Once reset, the thermostat needs to be configured again using the above steps. 

-------------------------------------

[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)