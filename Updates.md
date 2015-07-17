# Update

**Day 1 : 04/06/2015**

*   Explore more about how Novopay works.
*   Prepare questions.
*   Find challenges in setting up a centralized healthcare database.
*   Literature survey for centralized healthcare database.
*   Brainstorming session about the product's working.

**Day 2 : 05/06/2015**

*   Find out about OrientDB and its working. 
*   Learning basics of OrientDB. Chapter 1, Getting Started.

**Day 3 : 08/06/2015**

*   Understanding how to use jMeter. 
*   Exploring OrientDB's graph database capabilities.
*   Tested OrientDB using jMeter. [jxm file created]

**Day 4 : 09/06/2015**

*   Troubleshooting OrientDB. >.< [Command executor not found exception]
*   Exploring Couchbase 

**Day 5 : 10/06/2015**

*   Wrote python script to import csv file to CouchbaseDB. 
*   Set couchDB for jMeter. Error [JDBC Driver]User-specified log class 'org.apache.commons.logging.impl.LogKitLogger' cannot be found or is not useable.

**Day 6 : 11/06/2015**

*   Connected couchbase to jMeter using Simba JDBC Driver. 
*   Conducted tests on single cluster. [jxm file created]
*   Activated AWS EC2 server. 

**Day 7 : 12/06/2015**

*   Hosted OrientDB on EC2. 
*   Connect local machine to EC2.
*   Accessed OrientDB  server running on EC2 from machine
*   Setting up distributed OrientDB servers on multiple EC2 instances
*   Failed to configure the two OrientDB instances on two EC2 servers. Troubleshooting.

**Day 8 : 15/06/2015**

*   Set up IAM roles and users on EC2.
*   Configured distributed databases of OrientDB on two EC2 instances. They recognize each other and are working. 
*   Replication error. [Error on executing distributed request + Quorum 1 not reached for request ] 

**Day 9 : 16/06/2015**

*   Set up MongoDB on two instances of EC2. 
*   Started a replication server. Imported zips database.
*   Tested connection using jMeter. 500 threads 35seconds. 
*   Started writing python script to import pincodes to OrientDB. Faced error. Was too slow because I was trying to insert from localmachine to the database on ec2. 

**Day 10 : 17/06/2015**

*   Wrote python script to import our standard database of pincodes to OrientDB server. Changed approach from yesterday. Uploaded python scrip to ec2 and imported database from there. Much more faster.
*   Set execution mode to synchronous. On setting it to asynchronous, when I made a huge change to one database [importing the entire zipcode database], i got a migration error on the other server's database. Probably it has some buffer size which it surpassed. 
*   Conducted jMeter tests on OrientDB [2 nodes]
*   Understood theory of distributed database. Read a chapter on it.
*   Understanding MVCC. It creates snapshots, every time an update is made. If a read happens during an update, then the previous results are shown. After the new update has been successfully made, a pointer links to the latest record. 

**Day 11 : 18/06/2015**

*   Have to setup new EC2 instances on Khosla Labs account.  This is the to do list :- 

    *   Install Java. 
    *   Install Pip.
    *   Install PyOrient.
    *   Download Orient. [copy existing folder and change node name]
    *   Download jMeter. 

*   No AWS Account. Nothing useful. 
*   Read about different types of virtualization. Paravirtualization and Hardware-assisted Virtualization. EC2 has a PV and HVM version of Ubuntu. 

**Day 12 : 19/06/2015**

*   Got credentials to AWS account
*   Set up EC2 instances in Oregon and North Virginia. 
*   Set basic things up for OrientDB on both servers. 
*   Cannot ping the two servers across datacenters. 
*   Troubleshooting. :"( [Socket Connection Refused]

**Day 13 : 22/06/2015**

*   The reason why the database was not recognizing across data centers was because Server A would try to connect to Server B with it's public IP hoping to get connected to Server B's public IP. But Server B was broadcasting it's private IP (LAN's). Hence socket connection was being terminated. [ [](https://groups.google.com/forum/#)https://groups.google.com/forum/#!topic/orient-database/ehfKcInWZXs[ ]](https://groups.google.com/forum/#!topic/orient-database/ehfKcInWZXs)
*   Trying to import database into single server and synchronize between the two servers. Failed.

**Day 14 : 23/06/2015**

*   Imported database on both servers separately.
*   Encountered error. [](http://orient-database.narkive.com/j07g3SO0/orientdb-hot-alignment-still-not-recommended)http://orient-database.narkive.com/j07g3SO0/orientdb-hot-alignment-still-not-recommended
*   Not able to replicate across datacenters.
*   Ran tests on single server and jMeter on another instance. 500 Threads. 35s ramp up time. 

**Day 15: 24/06/2015**

*   Created Index on the database. To create an index, you NEED to add a property. Without a property, you can't create an index on that property. 
*   Okay. This is so screwed up. 

    *   DO NOT EVER TRY TO CREATE A DATABASE ON THE CLUSTER. Start a normal server. Create a database. When everything is good and you are happy, stop the server.
    *   Check the databases folder and go to your <database-name> folder. If you find more than one file, then database has been successfully created. 
    *   Now you can do two things.

        *   Start the distributed server. The said database will automatically copy itself to other databases in the cluster.  [autoDeploy=true]  ==> This method is very slow.
        *   Manually copy the <database-name> folder from databases folder to all your cluster and set them up. ==> This is a much faster method and is the recommended method.

*   Created Index on distributed server. Synchronous replication currently in use. Works beautifully. 
*   Conducted tests. 500 threads over 35 seconds. No challenge to the server. Finishes it in 36.3s. At about 13.8 requests/second.
*   Conducted tests 1000 threads over 10 seconds. Server took about 128 seconds. Roughly about 7.8 requests/second.

*   Latency decreased. But load was increased by 7 times [threads increased 2 times and time decreased by 3.5 times] but performance decreased only 1.78 times. 

*   Conducted tests on 1000 threads over 10 seconds on SINGLE node. Server takes 12.1 seconds. Roughly processes 82.9 requests/second. Performance is much much faster.

**Day 16: 25/06/2015**

*   Deleted one database by mistake. Things got screwed again. 
*   Reconfigured both databases. Lessons learnt:

    *   Database will not get configured to required states, if the nodenames change. In case you decide to create a new node, then the updated distributed-config files will have names of all the nodes that are a part of that cluster. So in case you try to update the database, then it will give the error "Quorum cannot be reached because there are no nodes available". 
    *   To create a database, always create the database on single cluster. First create it manually using the studio. Or using SQL, don't forget to add plocal. Then add stuff to the database to successfully create the database. 

*   Testing indexed database with asynchronous updates. 
*   Tested 1000 threads over 10 seconds. Asynchronous reads. Took 13 seconds. Roughly 79.3 requests/second. Performance much much better than in the same scenario on synchronous reads.

**Day 17 : 26/06/2015**

*   [](https://www.mail-archive.com/orient-database@googlegroups.com/msg09908.html)https://www.mail-archive.com/orient-database@googlegroups.com/msg09908.html

 Link helps partially to set a distributed sharded system. 

*    Trying to create a sharded database. Tried to set the distributed config. But only replication taking place. 
*   Khosla Labs Talk by Flipkart's Regunath B.

**Day 18: 29/06/2015**

*   Still stuck trying to achieve sharding on orientdb. No success. 
*   At wits end. 
*   MongoDB replication across data center not working

**Day 19 : 30/06/2015**

*   Set Couchbase 4.0 Developer Preview on EC2 one instance.
*   Created a cluster. Selected Index, Query and Data services. 
*   Inserted zips records to database. 
*   Ran jMeter tests on single node read. 

*   Set up Replication on Couchbase (XDCR) by using hostname as Public DNS. This helps in discovery across datacenters.

*   XDCR is synchronous. 
*   Inserted zips records to this XDCR configuration. 

**Day 20 : 1/07/2015**

*   Database screwed up. Would not start. Fresh installed again. 
*   Inserted zips database. 
*   Created Index. 
*   Conducted Read tests. XDCR is synchronous. 1000 threads over 10 seconds took 97seconds to read. 
*   Solved MongoDB cross data center replication. 

**Day 21 : 2/07/2015**

*   Okay understood the problem behind why couchbase would not start. It's because since my IP addressses change every day in the morning. The clusters fail to start as they are configured to start that way. So I have to do this every single time. 
*   Configured things again.
*   Learnt about Multi Dimensional Scaling

    *   Three things.

        *   Data : This is the basic get/put/insert. The data is stored and managed in these nodes. They required higher RAM since this has to be kept in memory.
        *   Index : This is the node that constantly builds and updates indexes. The index building part is done separately on another node to keep the rest of the machines free.
        *   Query : This is the node that is used for querying operations. All the queries are directed here. To process these queries, higher CPU power is required in these nodes to process more and more queries. These queries are then directed to the index servers to fetch the actual data after queries are processed. 

*   Implemented Multidimensional Scaling Model

**Day 22 : 3/07/2015**

*   Ran jMeter tests on MDS model. Performance is very similar to previous results with all services running on the same system. 
*   The Multi Dimensional Scaling model requires you to assign systems that have Data Services running, have higher RAM; Query Services have higher CPU power.

    *   2 Data Services running on : 4.88 GB RAM each.
    *   1 Index Service running on 4.88 GB RAM. 4vCPUSs. 
    *   1 Query Service running on 4vCPUs. 

*   Running 54000 hits in one hour. Sending in about 15requests/second. 

**Day 23: 6/07/2015**

*   Going through MapR. Reading documentation. 
*   Going through entire MapR environment and infrastructure.

    *   It does not have a single name node.  Therefor no single point of failure.
    *   Name node generally behaves as the bottleneck in Hadoop.
**   It saves meta data on every node. 
    *   It has Volumes. Volumes have containers. 
*

*   Trying to set MapR up on Linux. 

**Day 24 : 7/7/2015**

*   Tested couchbase again. Struggled at 20 requests per second.
*   Attended a call with Couchbase.

    *   Couchbase 4.0 is not ready. Will be ready by Septemeber end
    *   Couchbase 3.0 is the way to go. 

*   Decreased JVM heapsize to 2MB for jMeter. The heap size is inversely proportional to the number of threads it can process at a given time. 

**Day 25 : 8/7/2015**

*   Testing different heap size. 2MB heap size failed miserably. 
*   jMeter unable to handle so many threads. 

**Day 26 : 9/7/2015**

*   Set OrientDB on 4 servers. 
*   Stopped -_- No technical support
*   Set Couchbase on 4 servers. 

**Day 27 : 10/7/2015**

*   Wrote a REST service on Tornado (Python). 
*   Synchronous Index Handler. Got performance of about 2-3 requests/second. 
*   Bottleneck is definitely the server.
*   Converted the synchronous to asynchronous using GEVENT. Got about 60 rps. 
*   Ran four different servers (on same instance) and did load balancing with nginx. 
*   Still same performance. 

**Day 28 : 15/7/2015**

*   Tried to implement Connection pooling. Created a "Set" of connections. Borrowed from this set to connect to database. 
*   This resulted in the entire configuration becoming synchronous in nature. Didn't work out. 
*   Got a performance of about 3-5 requests/second.
*   Reverted back to gevent based asynchronous configuration.

**Day 29: 16/7/2015**

*   Got rid of gevent server. Changed it completely to run on Tornado's default server using Twisted. Got help from a developer of Tornado with Twisted on Tornado. [ [](http://stackoverflow.com/questions/31437022/twisted-api-for-couchbase-not-working-with-python-tornado)http://stackoverflow.com/questions/31437022/twisted-api-for-couchbase-not-working-with-python-tornado ]
*   Fifth Elephant Live Stream. Interesting sessions on how CAP theorem vs PACELC theorem, Product recognition done by Indix etc. 

**Day 30: 17/7/2015**
* Documentation
* Documentation
* Documentation

I forgot to mention,

* Documentation