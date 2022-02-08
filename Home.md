### ## # # Welcome to Docker-Client-SetUp wiki!

This simple wiki page helps an user to set up client for a docker server that runs in a different VM.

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


Docker service is an Inter-process type by default and is not exposed as service outside the server VM. This mandates the user to have docker-cli only in the same VM as that of the docker server. This can create hindrances such as providing access to all developers/SREs to manage docker containers.

To avoid this, this page explains the steps that can be followed to access docker services at our convenience, either from local pc or from any other VMs. Of course, convenience cannot be traded off with security, the Infrastructure should be secured thoroughly to block external/public access. 

1. Expose docker as service to external
2. Protect the service with
      1. Linux Firewall (IPTABLES/UFW/FIREWALLD)
      2. SSH certificates

###  1.  Expose docker as service to external

[root@myvm-centos ~]# cat /etc/docker/daemon.json

{

"hosts": ["tcp://0.0.0.0:2376","unix:///var/run/docker.sock"],

"tlscert": "/var/docker/cert/server/server-cert.pem",

"tlskey": "/var/docker/cert/server/server-key.pem", 

"tlsverify": true, 

"tlscacert": "/var/docker/cert/ca/ca-cert.pem",

"debug": true

}

 
The above file needs to be created at the mentioned path. For fresh installations, the file may not be available and needs to be created. 
hosts section provides the IP/Port details for external access as well as localhost access.

### Certificate creation process. 

 2. ### Create your own CA ( the organization's CA can also be used)
     a) openssl genrsa 2048 > ca-key.pem

     b) openssl req -new -x509  \
        -key ca-key.pem \
        -out ca-cert.pem

 3. ### Creating the Server's Certificate and Keys
     openssl req -newkey rsa:2048 -nodes -days 365 \
     -keyout server-key.pem \
     -out server-req.pem 


 4. echo subjectAltName = IP:<<PublicIP>> > extfile.cnf  // this can be DNS if available.

 5. ### Generate the X509 certificate for the server:
    $ openssl x509 -req -days 365 -set_serial 01 \
      -in server-req.pem \
      -out server-cert.pem \
      -CA ./../ca/ca-cert.pem \
      -CAkey ./../ca/ca-key.pem \
      -extfile extfile.cnf


 6. ### Creating the Client's Certificate and Keys    
    Generate the private key and certificate request:
   openssl req -newkey rsa:2048 -nodes -days 365 \
     -keyout client-key.pem \
     -out client-req.pem
   
  7. echo subjectAltName = IP:<<Public IP of client>> > extfile.cnf (DNS if available)
 
  8. ### Generate the X509 certificate for the client:
    openssl x509 -req -days 365 -set_serial 01 \
   -in client-req.pem \
   -out client-cert.pem \
   -CA ./../ca/ca-cert.pem \
   -CAkey ./../ca/ca-key.pem \
   -extfile extfile.cnf

  
  9. ### Safely move the below certs to client's path (~/.docker/)
      a) ca.pem
      b) client-cert.pem
      c) client-key.pem   
  
  10. ### Set up the below environment variables in the client.
      export DOCKER_HOST="tcp://<<DOCKER-SERVER-HOST>>:2376"
      export DOCKER_TLS_VERIFY=true

  11. Execute the below commands from client to access docker service from server host VM
      docker  --tlscert="/root/.docker/client-cert.pem" \ 
              --tlskey="/root/.docker/client-key.pem"   \
              --tlscacert="/root/.docker/ca.pem" ps


  12.###  Verification from Docker Server Host: 
       
      [root@myvm-centos ~]# docker run -dt nginx
      776e538d05bb5d589ae9e78ab3b3793c2bca09a5e587f3b9fe0a5bf1ce2087b7

      [root@myvm-centos ~]# docker ps
      CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS     NAMES

      776e538d05bb   nginx     "/docker-entrypoint.…"   5 seconds ago    Up 3 seconds    80/tcp    infallible_yonath

      f06d0b453cfc   nginx     "/docker-entrypoint.…"   44 seconds ago   Up 42 seconds   80/tcp    keen_poincare

  
 13. ### Verification from Client:
       root@myvm-2:~# docker  --tlscert="/root/.docker/client-cert.pem"\
                              --tlskey="/root/.docker/client-key.pem" \ 
                              --tlscacert="/root/.docker/ca.pem" ps
      
      CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS     NAMES

      776e538d05bb   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    infallible_yonath

      f06d0b453cfc   nginx     "/docker-entrypoint.…"   4 minutes ago   Up 4 minutes   80/tcp    keen_poincare
 


This concludes the verification/listing of docker processes running in a docker server, from a configured docker client.
      
