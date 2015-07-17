# Results

**ORIENTDB**

_Note: Database of India zip codes. _

_154823 documents. Each document has 11 attributes.  'Pincode' attribute is indexed._

_<u>Synchronous Updates</u>_

*   500 threads over 35 seconds. [2 nodes. Replication]

    *   No challenge to the server.  
    *   Time : 36.3s. 
    *   13.8 requests/second.

*   1000 threads over 10 seconds. [2 nodes. Replication]

    *   Time : 128 seconds.   
    *   Roughly about 7.8 requests/second.  

_<u>Asynchronous Update</u>_
* 1000 threads over 10 seconds [2nodes. Replication]
    * Time : 13 seconds
    * Roughly 79.3 requests/second
    * Performance much better than synchronous reads. 

**Couchbase**

Note: Database of zip codes. Pincode field is indexed. 

<u>Single Node</u>    
* 1000 threads over 10 seconds on SINGLE node   
    -Time: 29s  
    -Roughly about 34.6 requests/second  
    -slower than OrientDB with similar configuration   

<u>Two nodes</u>   
* 1000 threads over 10 seconds on Two nodes. Synchronous Updates   
    -Time: 97s  
    -Roughly about 10.4 requests/second  
    -Faster than OrientDB considering it is synchronous.   

<u>Four nodes MDS</u>    

*   4 Nodes. 2 running Data Services. 1 running Index and 1 running Query services. 1000 threads over 10 seconds. 

    *   Time: ~98.6s   
    *   Roughly about 10.14 requests/second.    

![](https://hackpad-attachments.s3.amazonaws.com/hackpad.com_0mcqLmxtziY_p.300288_1435913035051_Screen%20Shot%202015-07-03%20at%202.13.18%20pm.png)

*   32k seconds past. Thing holds up just fine. Hardly 10ish active requests per second.
*   Time : 5137s. The number of requests that were being sent towards the end decreased for some reason. 
*   Roughly about 10.5 requests/second. 0 Errors.   
***
*   4 nodes. 2 Data Services. 1 Index service. 1 Query service. 72,000 threads over 1 hours.
*   51113 threads processed. 3571s. 
*   Roughly 14.3 requests/seconds.
*   Error 1048 (2%).    
***
*   THE REASON FOR SUCH LOW PERFORMANCE was because every time it was querying the database, it was trying to establish a connection. This was very expensive. It was taking almost 0.5 seconds for that. 
*   To fix this, build a REST based API that uses a single connection. 
*   Built Python Tornado REST based API
*   Asynchronous. Uses a single thread. 

Results of REST API.

*   About 60 requests/second on a single REST based server.
*   About 60 requests/second on four servers with a load balancer on top managing incoming connections. 
*   Conclusion : The bottleneck is definitely on the database end.


**Verdict**

* OrientDB is slightly better with respect to performance of handling requests/second
* OrientDB is much much better because it provides the flexibility of customizing how exactly you want your data to be stored and replicated. 
* Couchbase is a clear winner when it comes to the ease of use and the entire process of setting things up. The entire experience of setting database is a pleasure.
* Couchbase provides live server statistics and metrics. Couchbase community edition lacks this! 
* Couchbase 3.0 has the option of Auto-Sharding which is not available in OrientDB yet. In OrinetDB there is only manual sharding. 
* Couchbase 4.0 gives you the MDS model with which you can optimize your queries/index and data storing servers in the way you want to. You can have instances with more RAM for your index and data servers and more CPU for query server. This way you don't have to invest heavily on machines with all facilities on all instances. 
* The couchbase 4.0, which has the MDS model, is still in development phase. It will be ready only in September. They have promised better performance in it. 

Use OrientDB where you need absolute control over where your data needs to be stored and how your replication needs to be. Also OrinetDB supports ACID transactions, so use it if you are maintaining transactions. 

Use Couchbase 4.0 if you want to separate your data, index and query services. If you want to spend less time on database configuration and want real time analysis of how your databases in your cluster are performing, go for Couchbase. 