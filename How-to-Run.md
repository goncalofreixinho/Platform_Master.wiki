This section will explain how to run the software correctly and effectively. To do this, it is necessary to follow some steps so that certain errors do not happen.

**NOTE: The way this implementation was designed, allows us to achieve the desired scalability and flexibility. If the developer wants to create a different model from the one he had already created the first time, and wants to have both models in production, he must make a new execution, thus creating a new cluster in which new machines are used, since Docker Swarm does not allow machines that already belong to a cluster to be added to another. This allows each model to be created separately, bringing us many advantages, as it is easier to manage the system, since we know it is only that model, and in case of failures, it is possible to debug them in a faster and more effective way.**

***


First, you need to have Docker installed on your machine and check that the Docker version is the same on all machines you intend to add to the Swarm Cluster, to avoid conflicts and errors.

`docker --version`

Next, you need to clone the repository to access the developed software.

`git clone https://github.com/goncalofreixinho/Platform_Master.git`

For the next step to run successfully, you need to ensure that you have SSH key permissions on the machines you want to be workers in your Swarm Cluster, using the username **"admin"** on all machines.

Check the value of the Token.

By default, the value of the database access Token is always the same. It is recommended to change this value by changing it in the "Token.env" file found in the root directory of the project.

Finnally, to run the Platform, you need to execute the command ./run with some arguments:

**1º Argument**: Python file for the created model.

**2º Argument:** Txt file containing the IPs of the machines that will be worker nodes (each ip must be on a different line).

**3º Argument:** IP that will be the manager node to start the Swarm Cluster.

For example:

`./run my_model.py list_ips.txt 123456789`

----------------------------------------------------------------------------------------------------------------
**NOTE:** If you want to terminate the Swarm Cluster, simply type the following command on all machines that are Workers in the Swarm Cluster.


`docker swarm leave`

And then do the following command on the Swarm Cluster Manager Machine.

`docker swarm leave --force`