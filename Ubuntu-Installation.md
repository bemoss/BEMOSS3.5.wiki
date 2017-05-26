[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------
# **Ubuntu installation on PCs** #



Ubuntu is required to install BEMOSS&trade;. Please follow the steps below to install Ubuntu on a PC or a Mac.

-------------------

### **1. Download Ubuntu 16.04.2 (Please follow Step 2 to install Ubuntu in VirtualBox)**

**Note:** **Ubuntu 16.04.2 Desktop** is recommended for use with BEMOSS&trade; OS. 

You can go to http://releases.ubuntu.com/16.04/ and download the image file. Either 32-bit or 64-bit version is fine.

------------------------------------

### **2. Download, install and configure VirtualBox** ###

### ** Download/install VirtualBox **  

* Go to https://www.virtualbox.org/wiki/Downloads

![Screen Shot 2014-08-20 at 8.46.57 PM.PNG](https://github.com/bemoss/wiki_images/blob/master/762609597-Screen%20Shot%202014-08-20%20at%208.46.57%20PM.PNG)

* Choose VirtualBox for your OS

To install on Windows choose: **Windows hosts** -> x86/AMD64

To install on Mac choose:     **OS X hosts** -> Intel Macs

* After the installation file is downloaded, run and install the VirtualBox software.

### ** Configure Virtual Machine** ###

After VirtualBox is installed and the Linux Ubuntu image has been downloaded, the virtual machine can be run and configured. The steps below describe Virtual Machine set up on a Mac host, which is the same as the set up on a PC host.

* Start VirtualBox and click "New" icon on the top left as shown below.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/mainpage_virtual%20box.PNG" width="600">

* Configure the name and operating system. Note that Ubuntu 32 bit was downloaded, therefore the 32 bit option was selected as shown below.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/createubuntusystem.PNG" width="600">

* Choose the amount of memory to allocate to your virtual machine guest OS (ubuntu). This memory will be unavailable to the host os (windows or Mac OS) while running the virtual machine. Note: a computer with 4 GB of RAM can probably allocate 1 GB for running the virtual machine.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/ram.PNG" width="600">

* Select 'Create a virtual machine hard drive now'.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/harddisk.PNG" width="600">

* Select 'VMDK (Virtual Machine Disk)'.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/vdmk.PNG" width="600">

* Select 'Dynamically allocated'.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/dynamicallocate.PNG" width="600">

* Choose the file size for the virtual hard drive. **We recommend at least 16GB.**

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/storage.PNG" width="600">

* Click "Setting" and "Display". Increase Video Memory to 128MB. Choose monitor count = 1. Check "Enable 3D Acceleration" box.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/display.PNG" width="600">

* Click "Setting" and "System". In the "Processor" tab, check "Enable PAE/NX" box.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/system.PNG" width="600">

* Click "Setting" and "Storage". Load the Linux image by click the “CD/DVD icon" next to "Controller: IDE" having "+" on it. 

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/diskload.PNG" width="600">

* Select the Linux Ubuntu file and find and select the ISO file - for Ubuntu 16.04.2 that was downloaded earlier, to mount, then choose start.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/chooseimage.PNG" width="600">

* Click "Install Ubuntu". This will take about an hour. The virtual machine will now have the Linux Ubuntu installed.

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/installubuntu.PNG" width="600">


### **Configure the Full-screen Visualization of Ubuntu on VitualBox** ###

* Start the VirtualBox

* At the VitualBox menu bar click > Devices > Insert Guest Additions CD image

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/fullscreen.PNG" width="600">

* Restart Ubuntu



### **Obtain IP Address Directly from the Router** ###



* At the VitualBox menu bar, click > Devices > Network > Network Settings > 

* At the Adapter 1 tab, change "Attached to:" from "NAT" to "Bridged Adapter" and then choose the corresponding network interface. 

<img src="https://github.com/bemoss/wiki_images/blob/354b19454c97d4ee8255efcf3fdcd65548d2eb07/network.PNG" width="600">

* Reset network connection setting, click > Devices > Network > Connect Network Adapter (redo this step again if the VM does not obtain the ip address)



-------------------------------------

[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)