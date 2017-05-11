[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------
# Installing BEMOSS&trade; Launcher Wizard
The screenshots below are taken from a Virtualbox system loaded with Ubuntu 16.04. If you plan to run BEMOSS&trade; on a different computer or single board computer with different OS, they may __look different__.

## Step 1: Update & Install git
Go to your VirtualBox.  Open the terminal.

Note: To locate the terminal, please click the top left icon and type "terminal". 

![](https://github.com/bemoss/wiki_images/blob/master/Terminal.png)

Update the system by typing in the following code in the terminal.  

(Please notice: the dollar sign $ below is the start of code, you do not need to type it in the terminal. This applies to all code examples in this Wiki.)<br>
`$ sudo apt-get update`<br>
<img src="https://github.com/bemoss/wiki_images/blob/145b4584fca172226f904ecb4c4fe88a99443567/aptget_update.PNG" width="600">

If you have not install git in your PC, this will be necessary, type the code below to install git. <br>
`$ sudo apt-get install git`<br>
<img src="https://github.com/bemoss/wiki_images/blob/145b4584fca172226f904ecb4c4fe88a99443567/aptget_git.PNG" width="600">

## Step 2: Clone BEMOSS&trade; Repo:
Download the BEMOSS&trade; main folder (including BEMOSS&trade; Launcher Wizard and other necessary installation&operation packages) to any prefered directory inside your local machine. Here Home directory is recommended<br>
Navigate to that directory (home directory is selected for this installation guide) and then, type: 

`$ git clone -b master https://github.com/bemoss/BEMOSS3.5.git`<br>
<img src="https://github.com/bemoss/wiki_images/blob/3dbca7997148e8a9dd38c817f1bd90269fc46300/clone_branch.PNG" width="600">

## Step 3: Finish:
After you clone the BEMOSS&trade; repo, you should be able to see the GUI folder inside BEMOSS&trade; main folder, where the BEMOSS&trade; Launcher Wizard located:<br>
<img src="https://github.com/bemoss/wiki_images/blob/887d15642a7433b50d065fe752096121eaaa9766/bemoss3.5folder.PNG" width="600">

At this moment, you already have BEMOSS&trade; Launcher Wizard on your computer. Next step, we are going to use BEMOSS&trade; Launcher Wizard to install the entire BEMOSS&trade; system. <br>

Please find the installation instruction [__HERE__](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-from-the-Wizard).

-------------------------------------

[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)