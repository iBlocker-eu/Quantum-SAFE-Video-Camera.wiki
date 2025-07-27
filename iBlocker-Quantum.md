##  Set up the server

```
+------------------+                +----------------------+
|      Client      |                |        Server        |
|  +------------+  |                |  +----------------+  |
|  |   Image    |  |                |  |      Image     |  |
|  |  Motionq   +--------------------->+    Motionqs    |  |
|  |   v0.0.1   |  |       Port 2022|  |     v1.0.3     |  |
|  +------------+  |                |  +-------+--------+  |
|                  |                |          |           |
+------------------+                |  Port 22 v           |
                                    |  +-------+--------+  |
                                    |  |                |  |
                                    |  | sshd on Server |  |
                                    |  |                |  |
                                    |  +----------------+  |
                                    |                      |   
                                    +----------------------+

```
### Prerequisites:

Below lines are un-commented in `sshd_config`:
```
AllowTcpForwarding yes
GatewayPorts yes
ListenAddress 0.0.0.0
ListenAddress ::
```

SERVER has container `iblocker/motionqs:v1.0.3` installed, which contains `OpenSSH_9.7-2024-08_p1, Open Quantum Safe 2024-08, OpenSSL 3.3.3 11 Feb 2025` (sshd -V), and ssh daemon is started as below:

```
/home/iblocker/openssh/sshd -D -e -f /home/iblocker/openssh/sshd_config -o HostKeyAlgorithms=ssh-ecdsa-nistp384-mldsa65 -o PubkeyAcceptedKeyTypes=ssh-ecdsa-nistp384-mldsa65 -p 2022 -o LogLevel=DEBUG3

```
##  Set up the client

### Prerequisites:

Client has container `iblocker/motionq:v0.0.2` installed, which contains `OpenSSH_9.7-2025-05_p1, Open Quantum Safe 2025-05, OpenSSL 3.3.3 11 Feb 2025` (ssh -V).


SSH Keys are created as below:

- login to container: `docker exec -it motion bash` and make sure that `/opt/oqs-ssh/ssh_config` contains below lines (in case `ssh-ecdsa-nistp384-mldsa65` is used):

  1. un-comment or add the line `IdentityFile ~/.ssh/id_ssh-ecdsa-nistp384-mldsa65`

  2. add `ssh-ecdsa-nistp384-mldsa65` to `HostkeyAlgorithms` and `PubkeyAcceptedKeyTypes` (comma-separated)

  3. add `curve25519-sha256@libssh.org` to `KexAlgorithms` (comma-separated)

  4. Run `rc-service oqs-sshd restart`

  5. Run `/opt/oqs-ssh/scripts/key-gen.sh`  - that will create the SSH-key and SSH-key.pub in `/home/motionq/.ssh` and in `/opt/oqs-ssh`. Keys are created based on  “active identity key files: id_rsa, id_ed25519 etc” from `/opt/oqs/ssh_config` and generates keys for each:

```
ls -ltr /home/motionq/.ssh/
-rw-r--r--    1 motionq  motionq       2849 Jul  5 15:13 id_ssh-ecdsa-nistp384-mldsa65.pub
-rw-------    1 motionq  motionq      11390 Jul  5 15:13 id_ssh-ecdsa-nistp384-mldsa65


ls -ltr /opt/oqs-ssh/
-rw-r--r--    1 root     root          2841 Jul  4 13:54 ssh_host_ssh-ecdsa-nistp384-mldsa65_key.pub
-rw-------    1 root     root         11382 Jul  4 13:54 ssh_host_ssh-ecdsa-nistp384-mldsa65_key

```
 Key `/home/motionq/.ssh/id_ssh-ecdsa-nistp384-mldsa65.pub` should be copied in advance to server container, `/home/iblocker/openssh/authorized_keys`

Test the SSH connection:
```
ssh -o HostKeyAlgorithms=ssh-ecdsa-nistp384-mldsa65 -o PubkeyAcceptedKeyTypes=ssh-ecdsa-nistp384-mldsa65    your_user@your_server -p 2022 -i /home/motionq/.ssh/id_ssh-ecdsa-nistp384-mldsa65 -o LogLevel=DEBUG3
```

Create the tunnel (video from iBlocker:8081 would be tunneled to your server):
```
 ssh -f -N -o ServerAliveInterval=60 -o HostKeyAlgorithms=ssh-ecdsa-nistp384-mldsa65 -o PubkeyAcceptedKeyTypes=ssh-ecdsa-nistp384-mldsa65   -o ServerAliveCountMax=10 -o ExitOnForwardFailure=yes -gnNT -R 8081:localhost:8081 your_user@your_server -p 2022 -i /home/motionq/.ssh/id_ssh-ecdsa-nistp384-mldsa65 -o LogLevel=DEBUG3
```

PS: after .pub key is copied to server in `/home/iblocker/openssh/authorized_keys`, server credentials (including server name, video ports etc) could be saved in `check_ssh_qtunnel.cgi`, which could be added in crontab (inside container - image `iblocker/motionq:v0.0.2`):

```
@reboot check_ssh_tunnel.cgi &
```
Then the user could commmit his own image containing his credentials.



-------------------------------// OLD APPROACH //-------------------------------------

```
+------------------+                +----------------------+
|      Client      |                |    iBlocker Host     |
|  +------------+  |                |  +----------------+  |
|  |            |  |                |  |                |  |
|  |   Docker   +--------------------->+     Docker     |  |
|  |    .46     |  |       Port 2222|  |      .33, oqs  |  |
|  +------------+  |                |  +-------+--------+  |
|                  |                |          |           |
+------------------+                |  Port 22 v           |
                                    |  +-------+--------+  |
                                    |  |                |  |
                                    |  |  sshd on Host  |  |
                                    |  |  .33, iblocker |  |
                                    |  +----------------+  |
                                    |                      |   
                                    +----------------------+

```

##  Set up the server

 Docker container on target host- 192.168.178.33:

```docker run -dit --network host --name oqs-ssh --restart unless-stopped openquantumsafe/openssh```

The --network host option will attach the container directly to your host's network, sharing its IP. The sshd in the container is now accessible from the outside using the host's IP address and the specified port (2222 per default).

If you want to seriously use this image to connect to a machine, it is strongly advised to change the default password of the oqs user. This can be done in the running container with ```docker exec -it oqs-ssh passwd oqs```

Or you build the image yourself with a different default password from the sources on Github⁠ - https://github.com/open-quantum-safe/oqs-demos

### Enable classical SSH

Because we want to be able to connect to our host that does not run OQS-SSH, we first need to enable classical SSH capabilities for the client on the host system.
		
After running the image, run a shell with ```docker exec -it oqs-ssh /bin/bash```

Run 
```
vi /opt/oqs-ssh/ssh_config
```
 and  uncomment the line # IdentityFile ~/.ssh/id_ed25519
    
 add ssh-ed25519 to HostkeyAlgorithms and PubkeyAcceptedKeyTypes (comma-separated)
    
 add curve25519-sha256@libssh.org to KexAlgorithms (comma-separated)

Save and exit your editor

Run ```rc-service oqs-sshd restart```

Run ```/opt/oqs-ssh/scripts/key-gen.sh```

Run ```ssh iblocker@localhost -p 22``` with <username> your host's username to test your setup


## Set up the client (192.168.178.46)

```docker run -it openquantumsafe/openssh ssh oqs@192.168.178.33 -p 2222```    - quantum-ssh connection from 192.168.178.46 to .33 (container to container).   pass is ```test1234```

Then ```ssh iblocker@192.168.178.33 -p 22```


