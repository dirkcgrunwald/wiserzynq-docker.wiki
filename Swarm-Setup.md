Swarm Cluster setup includes client side docker-machine, swarm cluster launching. The following steps illustrate how to deploy them.

**Prepare:**

* Download Openstack RC file and name is locally as spectrum-openrc.sh. You can find the file on your own openstack web at Project/Compute/Access & Security.

**Steps:**

* Install docker machine client

    Follow [docker-machine](https://docs.docker.com/machine/install-machine/) link. 

* Create a swarm token and record it(say $swarm_id)

    `docker run swarm create`

* Launch VM's to swarm cluster

    `./add_new_agent.sh`

    It might ask for arguments like master/agent, agent names etc.

* Set up environment to talk to the swarm master
    append the following line in .bashrc
    `eval $(docker-machine env --swarm swarm-master)`
    
