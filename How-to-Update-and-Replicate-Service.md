# Update Service

After the software run and the model is in production, if the developer wants to make some changes to the model, it is possible to do that update without having to create a new Stack or a new Swarm Cluster. To do that, you just need to perform the following command:

`./update`

**NOTE:**

If you want to change the type or model that is in production, without having to delete the created Swarm Cluster, it is possible, but you need to perform the following step:

Replace the code in the script.py file that is in the path **"Platform_Master/django/"** with the new code for the new model that you have developed. 

Then just run the update command described above.

# Replicate Service

The number of replicas that are launched by default of the Django service are three, however, the developer, after running the software and everything is active and functional, can change the number of replicas of this service, to as many as you want, these being distributed by Docker Swarm, by the nodes in the cluster. 

The argument has to be the number of replicas you want the Django Service to have. For example: 

`./replication 6`