#** How to Run the Software**

You need to have Docker installed on your machine and check that the Docker version is the same on all machines you intend to add to the Swarm Cluster, to avoid conflicts and errors.

`docker --version`

Next, you need to clone the repository to access the developed software.

`git clone https://github.com/goncalofreixinho/Platform_Master.git`

For the next step to run successfully, the developer needs to ensure that he has SSH key permissions [88] on the machines he wants to be workers in his Swarm Cluster, using the username "admin" on all machines.