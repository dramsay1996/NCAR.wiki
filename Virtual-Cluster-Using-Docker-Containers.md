To learn more about Linux administration and configuration of HPC systems, I built a "virtual cluster" using docker containers running on the Futures Lab hlphi02 computer.

1. Built hlphi02 using CentOS 7:
* Created bootable (CentOS7 minimal) USB using Rufus
* Used RAID 1 (redundant) disk partition
* Used Spider KVM over IP tool to remotely build machine

2. Installed docker on hlphi02 (will call "host" from now on)
`sudo yum install docker`

3. 