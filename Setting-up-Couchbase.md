# Setting up Couchbase

*   Install couchbase from here: [](http://www.couchbase.com/preview/couchbase-server-4-0)http://www.couchbase.com/preview/couchbase-server-4-0
*   To start couchbase server on your machine, follow this guide : [](http://docs.couchbase.com/admin/admin/Misc/start-stop-couchbase.html)http://docs.couchbase.com/admin/admin/Misc/start-stop-couchbase.html
*   Open the web console by going to _host:_2480/
*   Click on setup. Give your hostname as amazon EC2 instance Public DNS. This helps in recognizing servers even across data centers. 
*   Click whether you want to start a cluster or join a cluster
    *   If you want to start a cluster,
        *   Click on the type of service you want. Data, Index or Service, running on your  server.
        *   Give a administrator user name and password. 
    *   If you want to join a cluster,
        *   Give the hostname of the cluster you want to join.
        *   Give the username and password of the cluster you want to join. 

*   Once inside, you can now monitor your database server. 

In the Multi Dimensional Model, the three services that are running on your server are Data Services, Index Services and Query Services.

*   Data  : This is the basic get/put/insert. The data is stored and managed in  these nodes. They required higher RAM since this has to be kept in  memory.
*   Index  : This is the node that constantly builds and updates indexes. The  index building part is done separately on another node to keep the rest  of the machines free. Requires higher RAM again. 
*   Query  : This is the node that is used for querying operations. All the  queries are directed here. To process these queries, higher CPU power is  required in these nodes to process more and more queries. These queries  are then directed to the index servers to fetch the actual data after  queries are processed. 


**Tips**
* Using public dns of EC2 as hostname helps locate servers across and within data centers. 
* This also is a problem because everytime you shut your instances down, the public dns changes. This would require you to re-install couchbase again and set things up fresh. 
* You can maybe create a bashfile that will do re-intallation for you.    

        sudo dpkg -r couchbase-server
        sudo dpkg --purge couchbase-server
        sudo rm -r /opt/couchbase
        cd ~/couchbase
        sudo dpkg -i couchbase-server-enterprise_4.0.0-beta-ubuntu14.04_amd64.deb