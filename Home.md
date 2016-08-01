**Docker based cloud service that automates image building targeting the Xilinx Zynq processor and Analog Devices integrated radio chips (RFICs).**

## Architecture
This Synthesizing Cloud Service includes four modules: Web Frontend, Swarm Cluster Scheduling, Vivado Docker Image and Authentication Service.

//TODO: picture of overview of how these four modules interact

* The Web frontend provides a Restful API's for user to interact with our cloud service. It authenticates through the ldap service and encrypted with HTTPS protocol. 
* The Swarm Cluster module
* The Vivado Docker Image
* The Authentication Service

## Deployment Instructions

1. Create vivado docker images following the instructions in [vivado](Vivado Image Build) and push to private docker registry 

2. Set up swarm cluster following the instructions in [swarm](Swarm Setup).

3. Launch Web Service following the instructions in [webfront](WebFront Service).