**Docker based cloud service that automates image building targeting the Xilinx Zynq processor and Analog Devices integrated radio chips (RFICs).**

## Architecture

## Deployment Instructions

1. Create vivado docker images following the instructions in [vivado-build/README.md](https://github.com/dirkcgrunwald/wiserzynq-docker/blob/master/vivado-build/README.md) and push to private docker registry 

2. Set up swarm cluster following the instructions in [swarm/README.md](https://github.com/dirkcgrunwald/wiserzynq-docker/blob/master/swarm/README.md).

3. Launch Web Service following the instructions in [webfront/README.md](https://github.com/dirkcgrunwald/wiserzynq-docker/blob/master/webfront/README.md).