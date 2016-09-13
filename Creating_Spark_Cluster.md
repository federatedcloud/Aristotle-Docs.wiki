# Create Hadoop Cluster
[This script](../blob/master/General/Spark/hadoopcluster.sh) is used for creating a Hadoop cluster. It takes the same arguments as `euca-run-instances`, but it does not take the image id argument as `euca-run-instances` does. It creates instances of a default image which contains a Hadoop program.

This script will return the namenode's address and reservation id of the created cluster.

`Usage example: hadoopcluster.sh -n 5 -k username -g linux -t m1.large` 

This command will create a cluster that has 5 nodes. Each node is an instances of type "m1.large", has private key "username", and belongs to the "linux" group.


#Creating Spark Cluster
[This script](../blob/master/General/Spark/sparkcluster.sh) is used for creating a Spark cluster. It takes the same arguments as of `euca-run-instances`, but it does not take the image id argument as `euca-run-instances` does. It creates instances of a default image which contains a Spark program.

This script will return the namenode's address and reservation id of the created cluster.

`Usage example: sparkcluster.sh -n 5 -k username -g linux -t m1.large`

This command will create a cluster that has 5 nodes. Each node is an instances of type "m1.large", has private key "username", and belongs to the "linux" group.


#Terminate Spark Cluster 
[This script](../blob/master/General/Spark/terminatecluster.sh) takes the reservation id of a cluster as  an argument and terminates that cluster.

`Usage example: terminatecluster.sh <reservation-id>`
