The JMS was built to use Torque v5.x.x. It may work with previous versions, but this has not been tested. It probably won't work with versions earlier than v4.x.x.

If you already have Torque set up on your cluster, you can skip to [part 3](https://github.com/RUBi-ZA/JMS/wiki/Set-up-Torque#3-set-up-the-prologue-and-epilogue-scripts) of this section. There is no special way that you need to set up Torque. So long as the Torque clients (e.g. qsub, qstat, etc) are installed on the node that the JMS is or will be installed on, the JMS will work fine.

You can follow our intructions for setting up Torque, or get instructions directly from their [website](http://docs.adaptivecomputing.com/suite/8-0/basic/help.htm#topics/hpcSuiteInstall/manual/1-installing/installingTorque.htm%3FTocPath%3DTORQUE%2520Resource%2520Manager%7CInstallation%2520and%2520configuration%7CTORQUE%2520installation%2520overview%7C_____2)

### 1. Set up the head node

A Torque cluster consists of one head node and multiple compute nodes. Your compute nodes should be your most powerful computers that do all the work. Your head node does not need to be that powerful as it is simply responsible for distributing work to the compute nodes.

Torque is distributed with the JMS (in the `bin` directory of the project) or it can be downloaded from [here](http://www.adaptivecomputing.com/support/download-center/torque-download/). If you are running Ubuntu, we recommend using the distribution located in the `bin` directory as we have added a small script for installing torque. This script could also be adapted for other Linux distributions.
```
cd /srv/JMS/bin
tar xvf torque-5.0.0-1_JMS.tar.gz
cd torque-5.0.0-1_JMS
sh setup_torque_server.sh
```
By default, Torque is installed to `/var/spool/torque/`. This is where you will find all your important files for configuration.
 
### 2. Set up the compute nodes

With the head node set up, it is time to install the compute nodes. First, let's make sure that our head node is functioning correctly by setting it up to act as a compute node as well and submitting a job to it.

To set up your head node as a compute node, simply create the file `/var/spool/torque/server_priv/nodes` and add the following line to it:
```
<hostname> np=<num_cores>
```
Where \<hostname> is the name of the head node and \<num_cores> is the number of processors available on the head node. The nodes file will be used to add other nodes in the same way later. For the head node to communicate the a compute node, the pbs_mom process needs to be started on the compute node. As we are setting up the head node as a compute node, simply run:
```
sudo service pbs_mom start
```
If you check the state of your nodes, you should now have one node with it's state displaying as "free". Check the state by using the `qnodes` command.

If the above has worked, Torque has installed correctly. From here, you can continue installing the JMS. Once the JMS is installed, you can add additional nodes from the web interface via the "Settings" tab. This will still require some manual steps, but the JMS will provide you with specific instructions for setting up each of the nodes.