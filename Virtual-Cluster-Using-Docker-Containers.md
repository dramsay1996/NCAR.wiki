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

4. I then wrote a bash script to automate the creation of these docker containers. There is a lot of configuring that needed to be done to make them work together as a cluster and I did most of it using Docker exec commands. The script is

5. Build docker containers with `docker-compose up -d --scale container==2`

6. Enable passwordless ssh with public-private key authentication
Inside of Docker Container:
```
ssh-keygen
ssh-copy-id -i ~/.ssh/id_rsa.pub root@CONTAINERweWANTaccessTO
```

https://medium.com/@kobirosenstein/passwordless-ssh-between-docker-containers-feb68133dfce

7. Create a networked file system (NFS) on the host machine and mount in docker containers.

https://www.howtoforge.com/nfs-server-and-client-on-centos-7

You will need to re-run the containers with the --privileged flag to use the mount command.

8. Installing Slurm Workload Manager
 https://www.slothparadise.com/how-to-install-slurm-on-centos-7-cluster/

*Go to the schedMD website to get the latest .bz2 file and make sure it is in ~/rpmbuild/SOURCES
https://www.schedmd.com/downloads.php

*Install cpan
```
yum install cpan
```

Useful Tips:

Docker containers are very lightweight and quit if they aren't running a process. You will likely need to re-run your containers several times. To run one that stays running start it with /usr/sbin/init (systemd as PID1) and use -d flag to ensure it runs in the background. You'll then have a hanging shell so open a new shell and use docker exec to run bash in interactive mode.

```
docker run -d container_image_here /usr/sbin/init
docker exec -it container_id_here /bin/bash
```