Welcome to the Docker-Client-SetUp wiki!

This page helps an user to set up client for a docker server that runs in a different VM.

The user can be 
1. Developer
2. Docker administrator
3. SRE
4. Any other relevant roles in software.


Typically when docker server gets installed in a VM, it listens to a socket at /var/run/docker.sock by default. 

`[root@myvm-centos ~]# systemctl list-units | grep docker`

`sys-devices-virtual-net-docker0.device                                                      loaded active plugged   /sys/devices/virtual/net/docker0`

`sys-subsystem-net-devices-docker0.device                                                    loaded active plugged   /sys/subsystem/net/devices/docker0`

`docker.service                                                                              loaded active running   Docker Application Container Engine`

`docker.socket                                                                               loaded active running   Docker Socket for the API`



`[root@myvm-centos ~]# systemctl cat docker.socket`

`# /usr/lib/systemd/system/docker.socket`
`[Unit]`
`Description=Docker Socket for the API`

`[Socket]`
`ListenStream=/var/run/docker.sock`
`SocketMode=0660`
`SocketUser=root`
`SocketGroup=docker`

`[Install]`
`WantedBy=sockets.target`


This means docker service is an Inter-process type and is not exposed as service outside the server VM. This mandates the user to have docker-cli only in the same VM as that of the docker server. This can create hindrances such as providing access to all developers/SREs to manage docker containers.

To avoid this, this page explains the steps that can be followed to access docker services at our convenience, either from local pc or from any other VMs.

1. Expose docker as service to external
2. Protect the service with
      1. Linux Firewall (IPTABLES/UFW/FIREWALLD)
      2. SSH certificates
3. 

 


