[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------

# **Multi-node Configuration** #

BEMOSS&trade; can be scaled using multiple nodes. While a BEMOSS&trade; node can be hosted on a virtual machine or a real machine, multiple BEMOSS&trade; nodes can be hosted on multiple virtual machines on the same computer, multiple virtual machines on different computers, virtual machines, and real machines, or any combinations of Ubuntu system. The only requirement is that all machines that host BEMOSS&trade; node need to be on the same network.

Please follow the steps below:

# Step 1 - Modify Configure Files
This step is to be done in both BEMOSS&trade; node and core.
<br>
<br>
Open the BEMOSS™ Launcher Wizard Main Panel.  Click the Advanced Setting button. Click the Database tab. Click the Open Configure File button, two Postgresql configure files will be open automatically. 

The configure file (pg_hba.conf) should be updated using the following steps:<br>

Find the __line 92__, copy it and paste it as __line 93__ and __line 94__, then change the IP of __line 93__ from '127.0.0.1' to your BEMOSS CORE IP (for example 192.168.10.62); and change the IP of __line 94__from '127.0.0.1' to your BEMOSS node IP address (for example '192.168.10.xx')<br>

Change from:<br>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
To:<br>
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
host    all             all             192.168.10.62/32        md5
host    all             all             192.168.10.xx/32        md5
```

This will allow your BEMOSS&trade; node(s), using other IP address inside the subnet(from 192.168.10.1 to 192.168.10.255), to access your BEMOSS&trade; core's Postgresql database.<br>

<br>
Make sure your changes are saved, then close these configure files.


# Step 2 - Modify the 'multinode_data.json' file

To get started, all the nodes information can be edited in the 'multinode_data.json' file under BEMOSS&trade; main directory, as shown below:
<img src="https://github.com/bemoss/wiki_images/blob/841c3d03455b2cbb9355de774bf201aba59e1209/multinode1.PNG" width="600">

The one listed as the first entry of "known nodes" list is the core BEMOSS&trade;, others, therefore, become BEMOSS&trade; nodes. Usually, it is best to use the most powerful machine as the core, and less powerful ones as nodes. **Also, it is not recommended to run more than one core on the same network.** Once it is decided which machine is the core, and which machine(s) is the node(s), you can configure both the information of core and node(s) in the 'multinode_data.json' file.

If you have not configured PostgreSQL for multi-node during BEMOSS&trade; installation, [please follow the instruction here](https://github.com/bemoss/BEMOSS3.5/wiki/Post-Installation-Instruction#case2).

**Step 2.1 Configure the Core**<br>
Please navigate to BEMOSS&trade; main folder, find the 'multinode_data.json' and open it using a text editor. Then, modify the "know_nodes" entry by appending all the BEMOSS&trade; nodes' information to the end of the list, as shown below. All the BEMOSS&trade; core and nodes information should be included in this entry (including their IP addresses). And please make sure information of the BEMOSS&trade; core as the first element and keep "this_node" as the name of BEMOSS&trade; core<br>
<img src="https://github.com/bemoss/wiki_images/blob/master/multinode_n1.PNG"><br>

**Step 2.2 Configure the Node**<br>
Similar to the core, please navigate to BEMOSS&trade; main folder, find 'multinode_data.json' and open it using a text editor. Keep the content of "know_nodes" as exactly the same as what you did for BEMOSS&trade; core's 'multinode_data.json' file. And modify "this node" entry into the name of BEMOSS&trade; node that you are operating at.<br>

<img src="https://github.com/bemoss/wiki_images/blob/master/multinode_n2.PNG"><br>



**Step 3. Configure Cassandra**<br>
This step is to be done in both BEMOSS&trade; node and core.

In the BEMOSS&trade; main folder, please locate the "cassandra_settings.txt" file and put IP addresses of core and node(s) to "seeds" field in"cassandra_settings.txt" file, as shown below: <br>
<img src="https://github.com/bemoss/wiki_images/blob/master/cassandra_setting.PNG">
  
Note: If you did not use the same Cassandra cluster name, username and password during the installation in all nodes and the core, as instructed in [the installation](https://github.com/bemoss/BEMOSS3.5/wiki/Installing-BEMOSS-from-the-Wizard), then it needs to be set properly now. For this, please go to BEMOSS&trade; main folder and delete "cassandra_settings.txt" from both the BEMOSS&trade; core and the BEMOSS&trade; node. After this, when you run BEMOSS&trade;, it should ask you for database parameters again. This time, please make sure to use same parameters for all nodes and the core. 

**Step 4. Configure Multi-node Public-Private Key**<br>
Two sets of public/private keys are randomly generated at BEMOSS&trade; installation time. However, the public keys need to be exchanged between the node and the core.  
<br>
<br>
To do this, please navigate to BEMOSS3.5>>Agents>>MultiNodeAgent>>public_keys folder. 
<br>
<br>
For the BEMOSS&trade; Core, please provide "client1.key" and "server1.key" to the BEMOSS&trade; node. In BEMOSS&trade; node, please replace these files (overriding your existing files) in your public_keys folder.
<br>
<br>
For the BEMOSS&trade; Node, please provide "client2.key" and "server2.key" to the BEMOSS&trade; core. In the BEMOSS&trade; Core, please replace these files (overriding your existing files) in your public_keys folder.


-------------------------------------
[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)