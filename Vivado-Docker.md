Vivado Docker setup includes vivado image build, license manager deployment and personal docker registry. Follow the [link](https://docs.docker.com/registry/deploying/) to deployment the personal docker registry at first. Then follow the instructions below for the other two modules.
### Vivado Image Build
It only involves codes in ${project}/vivado-build.

1. Create vivado-base image

This step is to install vivado build tools on ubuntu 14.04 which involves manual GUI setup. The following
steps are to set up X11 forwarding.

**Prepare:**

Download Vivado [here](http://www.xilinx.com/support/download.html).

1.1 Turn off the access control so that anyone can connect to the host x11 server.

`xhost +`

1.2 Launch docker container(replace $PATH_TO_VIVAODI_FILE with the path to the downloaded vivado file)

`sudo docker run -it --name=vivado-base -v $PATH_TO_VIVAODI_FILE:/mnt  -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=unix$DISPLAY ubuntu:14.04 /bin/bash`

1.3 Install library in the docker container

`sudo apt-get update && apt-get install libxtst6 libxrender1 libxi6 git unit`


1.4 Run setup

`./xsetup`

1.5 Change permission(replace the $version with vivado version, e.g. 2014.4)

`chmod -R a+rw /opt/Xilinx/Vivado/$version`

1.6 Commit docker change(replace the $version with vivado version, e.g. 2014.4)

`sudo docker commit vivado-base vivado-base${version}:1.0`

2. Create vivado-build image
This step is to create docker image based on vivado-base for authentication, permission etc.

2.1 Create bitbucket account for the cloud service [here](https://bitbucket.org)

2.2 Generate ssh keys for the bitbucket and store the keys as id_rsa, id_rsa.pub in sshkeys directory

2.3 Run setup(replace $version with vivado version and $registryIP with docker private registry IP)

`./setup $version $registryIP`

**Note: run setup.sh script in web front at first to initialize redis clients.**

### License Manager Deployment

It only involves codes in ${project}/zync-lm.

**TODO**

### FAQ
1. what are some hardcoded path I need to know?
	/vivado: working directory
	/vivado/build: mounting volume path
2. what is the ENV directory
	It is used in chpst command in the entrypoint.sh to adjust correct HOME environment  