# Update Service

# Replicate Service

The number of replicas that are launched by default of the Django service are three, however, the developer, after running the software and everything is active and functional, can change the number of replicas of this service, to as many as you want, these being distributed by Docker Swarm, by the nodes in the cluster. 

The argument has to be the number of replicas you want the Django Service to have. For example: 

`./replication 6`