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

https://medium.com/@kobirosenstein/passwordless-ssh-between-docker-containers-feb68133dfce