[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | **Installation Guide** | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------
# Installing BEMOSS&trade; (OS & WEB UI)
The screenshots below are taken from a Virtualbox system loaded with Ubuntu 16.04. If you plan to run BEMOSS&trade; on a different computer or single board computer with different OS, they may __look different__.
<br>

If you have not download BEMOSS&trade; Launcher Wizard to your computer, please follow the instruction on [Installing BEMOSS&trade; Launcher Wizard page.](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-Launcher-Wizard)

# Step 1: Launch BEMOSS&trade; Launcher Wizard
Open the GUI folder inside your BEMOSS&trade; main folder, it should look similar like this:<br>
<img src="https://github.com/bemoss/wiki_images/blob/4d8c9f42dcebb93502acfa201d3c6eb098d01fb3/guifolder.PNG" width="600">

Please find the file __startBEMOSS_GUI.sh__, this file will start BEMOSS&trade; Launcher Wizard for you every time.
<br>

There are two options for running the BEMOSS&trade; Launcher Wizard:

1. Right click on any blank space in the GUI folder and click "Open in Terminal" option, then a terminal window will be opened. Input 

    `$ ./startBEMOSS_GUI.sh`<br> 

<img src="https://github.com/bemoss/wiki_images/blob/cc1a7df44a23000f4696314e277530f064840ce1/startbemossgui.PNG" width="600">

2. Or you can open the terminal at any place, run the startBEMOSS_GUI.sh file under correct directory by typing 

    `$ ./#your_bemoss_main_folder_path/GUI/startBEMOSS_GUI.sh`<br> 

please remember to replace #your_bemoss_main_folder_path into your real GUI path.
<img src="https://github.com/bemoss/wiki_images/blob/cc1a7df44a23000f4696314e277530f064840ce1/runbemossgui.PNG" width="600">

Then input your system password when asked.
<img src="https://github.com/bemoss/wiki_images/blob/cc1a7df44a23000f4696314e277530f064840ce1/systempasswdforgui.PNG" width="600">

If it is the first time running this BEMOSS&trade; Launcher Wizard, some package will be installed for the Wizard to run, after that, the BEMOSS&trade; Launcher Wizard main panel will appear.<br>

<img src="https://github.com/bemoss/wiki_images/blob/4ac713f46c4ff6a2e4fc5e77604deedbabd840b8/gui.PNG" width="600">

Once it is launched, you can see the IP of your machine (IP address is necessary to visit BEMOSS&trade; WEB UI later).<br>

If **BEMOSS&trade; has already been installed** and [the Postgresql database has been configured](https://github.com/bemoss/BEMOSS3.5/wiki/Post-Installation-Instruction), you can run BEMOSS&trade; V3.5 now by click the __Run BEMOSS__.<br>

If **BEMOSS&trade; has not been installed**, please proceed to Step 2.



# Step 2: BEMOSS&trade; Installation
Click on the __Run BEMOSS__ button on the main panel, a pop-up window will appear to ask if you want to install BEMOSS now. Please click 'OK' to start install the entire BEMOSS software platform.<br>
<img src="https://github.com/bemoss/wiki_images/blob/4ac713f46c4ff6a2e4fc5e77604deedbabd840b8/installbemoss.PNG" width="600">

# Step 3: Follow the Instruction on the Installation Terminal
A new terminal will prompt for the BEMOSS&trade; installation. The whole installation process might take about 30 minutes to 1 hour depending on different PC and OS. Before executing the installation, you may need to input your system password again to preceed the process<br>

<img src="https://github.com/bemoss/wiki_images/blob/cc1a7df44a23000f4696314e277530f064840ce1/passwdforinstallation.PNG" width="600">

## Input customized information
When installation is about to finish, the following information might be required:

- Define superuser for Django:<br>

<img src="https://github.com/bemoss/wiki_images/blob/fe73f8943fca714ca9f8b0f1c4ee311b7e824e8c/createdjangosuperuser.PNG" width="600">

When asked whether you want to create a Django superuser, please type 'yes', then give the username. **[[For the superuser username, currently we do NOT support customized username, so please type in 'admin'.]]** Next, input your E-mail address. Finally, set the password.  **Please remember this password as it will be used to log on to BEMOSS UI with the username: admin**

- Cassandra Database Initialization:<br>
<img src="https://github.com/bemoss/wiki_images/blob/fe73f8943fca714ca9f8b0f1c4ee311b7e824e8c/createcassandracluster.PNG" width="600">

In the terminal, you will be asked to provide 1. Cassandra cluster-name, 2. database username and 3. database password. These information can be anything you like. You can also hit 'Enter' without any input, to use default values (username: bemoss, password: bemoss, cluster_name: bemosscluster).
**If you are using BEMOSS on multiple machines in a multi-node structure, make sure you use the same cluster-name, database username and database password for all nodes.**

# Step 4: Finish BEMOSS&trade; Installation
Until now, you have BEMOSS&trade; installed in your system, please follow __Step 5__ below to finish the post-installation configuration before running BEMOSS&trade;.
<img src="https://github.com/bemoss/wiki_images/blob/fa09941e3288bd0c383df4f50c35ae2c14ce2244/CompleteInstallation.PNG" width="600">

# Step 5: Post-installation Configuration
There is one last thing need to be done before BEMOSS&trade; can be used, which is to configure Postgresql database. You can find the instruction [__HERE__](https://github.com/bemoss/BEMOSS3.5/wiki/Post-Installation-Instruction).


-------------------------------------

[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)