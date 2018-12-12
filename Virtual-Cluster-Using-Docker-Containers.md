To learn more about Linux administration and configuration of HPC systems, I built a "virtual cluster" using docker containers running on the Futures Lab hlphi02 computer.

1. Built hlphi02 using CentOS 7:
* Created bootable (CentOS7 minimal) USB using Rufus
* Used RAID 1 (redundant) disk partition
* Used Spider KVM over IP tool to remotely build machine

2. Installed docker on hlphi02 (will call "host" from now on)

`sudo yum install docker`

3. Created a basic docker compose file and dockerfile to generate docker containers. 

docker-compose.yaml
```
version: '3'
services:
  container:
    build:
       context: .
       dockerfile: Dockerfile
```
Dockerfile.txt

```
#using a centos base image
FROM centos:latest

#install sytemd and ssh
RUN yum install -y systemd openssh-server openssh-clients dbus

RUN systemctl enable dbus

RUN mkdir /var/run/sshd
RUN echo 'root:password' | chpasswd
RUN sed -i 's/PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

# SSH login fix. Otherwise user is kicked off after login
RUN sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd

ENV NOTVISIBLE "in users profile"
RUN echo "export VISIBLE=now" >> /etc/profile

VOLUME [ "/sys/fs/cgroup" ]
CMD ["/usr/sbin/init"]
```
4. Build Dockerfile with `docker-compose build --no-cache`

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