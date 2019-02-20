Virtual HPC clusters are useful HPC test environments. Using containers or virtual machines, they simulate a real HPC cluster without the need for many systems. While their performance is not comparable to an actual HPC system, they are simple to rebuild if broken and therefore make a good place for testing software on a small scale. Building one is also an excellent way to learn about HPC architecture and become familiar with some software tools that are useful in many other applications. I am building a virtual cluster using Docker Containers running on hlphi02 in the Futures Lab. This is an overview of how I accomplished this.

1. Imaged/built hlphi02 with CentOS 7:
* Created bootable USB using Rufus (CentOS7 minimal image)
* Set RAID 1 (redundant) disk partition during installation
* I used a Spider KVM over IP for remote access to the server during the build

2. Installed Docker on hlphi02 (referred to as "the host" from now on)

`sudo yum install docker`

There were plenty of other software necessary for this project that was installed by the Futures Lab provisioning software (SaltStack)

3. After the host was setup, I created a Dockerfile for my basic node image. This included installation of all the software I want to have on each node, changes to a few settings to configure SSH, creation of a few directories, and the running of init as PID0.

```
#using a centos base image
FROM centos:latest 

#install sytemd and ssh
RUN yum install -y systemd openssh-server openssh-clients dbus nfs-utils munge munge-libs munge-devel rng-tools

RUN systemctl enable dbus

RUN mkdir -p /mnt/nfs/home
RUN mkdir -p /mnt/nfs/var/nfsshare
RUN mkdir -p /etc/munge/
RUN mkdir ~/.ssh/

RUN echo "password" | passwd --stdin root

RUN sed -i 's/PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

# SSH login fix. Otherwise user is kicked off after login
RUN sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd

ENV NOTVISIBLE "in users profile"
RUN echo "export VISIBLE=now" >> /etc/profile

VOLUME [ "/sys/fs/cgroup" ]
CMD ["/usr/sbin/init"]
```

4. I then wrote a bash script to automate the creation of these docker containers. There is a lot of configuring that needed to be done to make them work together as a cluster and I did most of it using Docker exec commands. The script is below:

```
script here when complete
```
Followed this guide to setup passwordless ssh between the containers:

https://medium.com/@kobirosenstein/passwordless-ssh-between-docker-containers-feb68133dfce

I did this a little different than described in the above guide. Primarily, rather than create a public key for each container, I created a single public/private key pair on the host machine and used the "docker cp" command to move these to the containers once they were running (see the lines in the script). I put them in both the .ssh folder and put the public key in the authorized keys file. I realize this is redundant and would like to try just using the authorized keys file for authentication (no public key in the .ssh folder) when I have the time.

I also would like to automate the creation of a unique public/private key pair for each container to improve the security of the cluster (not really an issue on my host machine but in most cases this is more important).

7. I created a networked file system (NFS) on the host machine and mounted in docker containers. This was straightforward.

https://www.howtoforge.com/nfs-server-and-client-on-centos-7

8. After NFS was setup, the script installs slurm (and munge, an authentication tool that slurm is dependent on).

I used this page as a guide for writing this part of the script:

 https://www.slothparadise.com/how-to-install-slurm-on-centos-7-cluster/

Note: it is important to install munge after creating the munge and slurm users and groups.

Similarly to the ssh key, I created the munge key on the host machine using the random number generator:

```
$ dd if=/dev/random bs=1 count=1024 >/etc/munge/munge.key

```
The script copies the key to the containers.

For slurm, I downloaded the source to the host machine NFS folder using:
```
wget http://www.schedmd.com/download/latest/slurm-18.08.5-2.tar.bz2
```
Then created RPMs on the host machine using rpm-build. This requires some dependencies which can be found in the "How to install Slurm on a CentOS 7 Cluster article above. 

```
sudo yum install mariadb mariadb-devel mariadb-server -y

yum install cpan
```

Once the RPMs are built on the host machine, I copied them into the /var/nfsshare directory. Using another script that I copy into the nodes using Docker cp, I install the RPMs on every node. In my script it is referred to as "localRpmInstaller".