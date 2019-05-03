Notes from build of new HPE Proliant DL380 in NCAR Machine Room. Using Centos 7.5 due to problems running 7.6 on the machine.

1. Created a bootable USB using Rufus. Centos 7.5 was found here:

http://archive.kernel.org/centos-vault/7.5.1804/isos/x86_64/

2. Installation options (going through installer GUI):
Manual Partitioning (LVM)
Partitions Sized As Follows:

* /boot: 1 GB
* /boot/efi: 1 GB
* /var: 2 GB (THIS SHOULD BE MUCH BIGGER I NOW REALIZE)
* /: 20 GB
* swap: 16 GB (not sure if this is the size of ram on this machine but that's what I was aiming for)
* /home: 705.17 GB (everything that was left, did last and left space allotted input blank)

3. Basic Configuration:

Set static IP, add DNS Server Addresses

Get to /etc/sysconfig/network-scripts/ifcfg-eno1 (the file name is whatever network device you are using, usually the first one that comes up besides "lo" (loopback) when you run command `ip a`)

<<<EXPLAIN HOW IP SITUATION IS CONFIGED IN FL HERE>>>

Add 192.168.0.149 hlmgt1 to the hosts file so it is easy to send stuff via ssh to hlmgt1 (useful for key distribution)

4. Distribute keys for remote ssh. 

Use `ssh-keygen` to generate an ssh key for this machine. Then transfer this to the mgmt node, which can be done using ssh. This requires some level of access to hlmgt1. I couldn't get this (my thought is I am only able to get onto it from login node, so ssh from aurora wouldn't allow me to gain access via ssh) so I transferred it to my machine (hlphi02) and then copy and via windows on my laptop to hlmgt1.

5. Once this is done, aurora can now be ssh'd too and is ready to start doing things for the futures lab. The first thing is installing the software for the aurora accelerator cards.