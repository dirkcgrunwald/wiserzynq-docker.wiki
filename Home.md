**Docker based cloud service that automates image building targeting the Xilinx Zynq processor and Analog Devices integrated radio chips (RFICs).**

## Architecture

## Deployment Instructions

1. Create vivado docker images following the instructions in [vivado](Vivado Image Build) and push to private docker registry 

2. Set up swarm cluster following the instructions in [Swarm](Swarm Setup).

3. Launch Web Service following the instructions in [webfront](WebFront Service).