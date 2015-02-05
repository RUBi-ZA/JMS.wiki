If you already have Torque set up and working on your cluster, you can move on to [setting up the JMS project](https://github.com/RUBi-ZA/JMS#1-download-and-setup-the-jms-project). There is no special way that you need to set up Torque. So long as the Torque clients (e.g. qsub, qstat, etc) are installed on the node that the JMS is or will be installed on, the JMS will work fine. The only change you will need to make to an existing set up will be creating/modifying your prologue and epilogue scripts later.

You can follow our instructions for setting up Torque, or get instructions directly from the [Torque website](http://docs.adaptivecomputing.com/suite/8-0/basic/help.htm#topics/hpcSuiteInstall/manual/1-installing/installingTorque.htm%3FTocPath%3DTORQUE%2520Resource%2520Manager%7CInstallation%2520and%2520configuration%7CTORQUE%2520installation%2520overview%7C_____2).

The following instructions are for setting up Torque on Ubuntu 12.04+ (they may also work for earlier versions of Ubuntu).

### 1. On the head node

In this example, we will call our master node `torqueserver` and use the IP address `123.1.2.3`. You should replace the IP address with your own.

Install Torque server:
``` bash
sudo apt-get install torque-server torque-scheduler torque-client
```

Open `/etc/hosts` and add the following line:
``` bash
123.1.2.3 torqueserver
```

Torque will start automatically after you install it. You will need to kill the processes before continuing. First, we need to determine the PIDs of the Torque processes. Type the following command:
``` bash
ps -ef | grep pbs
```

You should get output like this:
``` bash
david    18688  8595  0 14:47 pts/5    00:00:00 grep --color=auto pbs
root     26543     1  0 Jan30 ?        00:03:43 pbs_server
root     26696     1  0 Jan30 ?        00:01:09 pbs_sched
```

The second column is the PID. You need to kill `pbs_server` and `pbs_sched`. Do this with `kill -9 PID`:
``` bash
sudo kill -9 26543
sudo kill -9 26696
```

Run the following command to start `pbs_server` in "create" mode:
``` bash
sudo pbs_server -t create
```

This will initialize a new PBS database, which will store your server and queue settings. You can set up `pbs_server` settings and queues using the `qmgr` command (see Torque documentation for this) or you can do it via the JMS settings page. Either way, you should at least set a server administrator using `qmgr`:
``` bash
qmgr -c "set server managers = your_username@torqueserver"
qmgr -c "set server operators = your_username@torqueserver"
```

Restart the server:
``` bash
sudo qterm
sudo pbs_server
sudo pbs_sched
```

Normally there would be more configuration to do on the server to get Torque working, but the JMS will allow us to do that from the web interface later.

### 2. On the compute nodes

Install the required packages:
``` bash
sudo apt-get install torque-client torque-mom
```

Set the server name in `/var/spool/torque/server_name` to `torqueserver` and add the following entry to `/etc/hosts`:
``` bash
123.1.2.3 torqueserver
```

If `pbs_mom` is running, kill it and start it again:
``` bash
ps -aux | grep pbs_mom
kill -9 <PID>
pbs_mom
```

### 3. Finally...

You will need to make sure you can ping the node based on its hostname (or which ever name you use when you add it via the JMS later):
``` bash
ping node_hostname
```

If pinging fails, add the node IP address and hostname to `/etc/hosts`:
``` bash
<node_ip_address> <node_hostname>
```

On the head node, restart `pbs_server` and `pbs_sched`:
Restart the server:
``` bash
sudo qterm
sudo pbs_server
sudo pbs_sched
```