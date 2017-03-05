# FreeSWITCH as a docker systemd service
The instructions here will describe how to run the docker instance and setup all the ports in iptables without doing direct port maps via docker which can be extremely slow and take up a lot of RAM.

## Requirements
* Running ubuntu which has systemd support
* Packages: git, python

# NOTE: These instructions are new
If you do come across an issue please file an issue. 

# Instructions
Start this in the directory of the root of the project.

```
sudo ln -s $PWD/sysv/docker.freeswitch.py /usr/local/bin/
sudo cp sysv/systemd/docker.freeswitch.service /lib/systemd/system/
# Modify /lib/systemd/system/docker.freeswitch.service. Look at modification options below.
sudo systemctl daemon-reload
```

## systemd configuration parameters
*Note:* Whenever you change the systemd service file for the freeswitch container, always make sure to do a ```systemctl daemon-reload```

* By default the base container that will be run will be betterswtich/freeswitch-container. If you have a local build or want to use different remote build then change the start to use -c <CONTAINER_NAME>
  * Example: ```-c madrussian/freeswitch-container```
* By default the name that is given to the running container is *freeswitch-run*. If you wish to change this then pass in -n <NAME>. This might be useful if you are running multiple freeswitch containers at the same time.
* If you wish all the IPTables mapping to be done via a different IP then you can specify that via ```-b <BIND_IP> --dev <BIND_DEV```
  * Example: Lets say my host I'm running this on has an IP of 192.168.0.100 on eth0 but I want it to bind to 192.168.0.200.
  * ```-b 192.168.0.200 --dev eth0```

### Mapping a local path to the docker container
This is really useful to ensure that you can modify your configurations that the docker container is using. First the setup.
```
Local host home: /home/ubuntu
Local host conf path: /home/ubuntu/freeswitch_conf
Docker local conf path: /root/freeswitch
Docker freeswitch location: /usr/local/freeswitch/conf
```

```
# Download the freeswitch source
cd /tmp/;
git clone https://freeswitch.org/stash/scm/fs/freeswitch.git -b v1.6.9 

# Copy over the vanilla configuration
cp -R freeswitch/conf/vanilla /home/ubuntu/freeswitch_conf
```

**Modifications to systemd service file**
```
-p /home/ubuntu/freeswitch_conf
```

**Changing remote path**

While this can be be done its often not recommended due to permissions. FreeSWITCH needs to have all associated files to it have the ```freeswitch:daemon``` permissions and your docker host will not have those. While you could chown your local docker files this could screw up your own working files. This is why by default they go into /root/freeswitch in the docker instance.

If you still wish to change it:
```
-r /usr/local/freeswitch/conf
```

** Making changes to local freeswitch**

Whenever you make a change make sure to run:
```sudo docker exec -it freeswitch-run /bin/fs_sync```

# Running
```
# Enable
sudo systemctl enable docker.freeswitch

# Start
sudo systemctl start docker.freeswitch

# Stop
sudo systemctl stop docker.freeswitch
```

# Interacting
Once the service is running then you have several ways to interact

**Terminal**
```
sudo docker exec -it freeswitch-run /bin/bash
```

**Freeswitch event port**

[https://freeswitch.org/confluence/display/FREESWITCH/mod_event_socket](mod_event_socket)
