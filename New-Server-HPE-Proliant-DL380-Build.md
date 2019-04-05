Notes from build of new HPE Proliant DL380 in NCAR Machine Room. Using Centos 7.5 due to problems running 7.6 on the machine.

1. Created a bootable USB using Rufus. Centos 7.5 was found here:

http://archive.kernel.org/centos-vault/7.5.1804/isos/x86_64/

2. Installation options:
Manual Partitioning (LVM)
Partitions Sized As Follows:

* /boot: 1 GB
* /boot/efi: 1 GB
* /var: 2 GB
* /: 20 GB
* swap: 16 GB (not sure if this is the size of ram on this machine but that's what I was aiming for)
* /home: 705.17 GB (everything that was left, did last and left space allotted input blank)
