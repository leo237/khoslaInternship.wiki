Setting OrientDB
Installation

   - Follow installation guide here : http://orientdb.com/docs/last/Tutorial-Installation.html

Setting up Single Server

    -Move to <orientDB_Home_directory>/bin [Henceforth the orientDB Home folder will be referred as OrientDB]

    -Start ./server.sh to fire up a OrientDB server.

    -Set your node name to something meaningful so that you can use this name later, in case you want to use a distributed configuration.

    -Set a password. 

    -Your server is up and running.

    -Either use console using ./console.sh from bin directory or navigate to their web console by going to host:2480/

    -You can change orientDB confiuration by modifying the OrientDB/config/orientdb-server-config.xml

Setting up Distributed Configuration

    -Navigate to OrientDB/config.

    -Open up hazelcast.xml

    -Now you have three options:

    -Auto Discovery using hazelcast's multicast group. [Works within personal LANs]

    -Auto Discovery within an Amazon EC2 cluster.

    -Manual IP configuration. This is required for Cross Data Center connections.

Edit the hazelcast.xml file and make necessary changes

    <?xml version="1.0" encoding="UTF-8"?>

    <!-- ~ Copyright (c) 2008-2012, Hazel Bilisim Ltd. All Rights Reserved. ~

            ~ Licensed under the Apache License, Version 2.0 (the "License"); ~ you may

            not use this file except in compliance with the License. ~ You may obtain

            a copy of the License at ~ ~ http://www.apache.org/licenses/LICENSE-2.0 ~

            ~ Unless required by applicable law or agreed to in writing, software ~ distributed

            under the License is distributed on an "AS IS" BASIS, ~ WITHOUT WARRANTIES

            OR CONDITIONS OF ANY KIND, either express or implied. ~ See the License for

            the specific language governing permissions and ~ limitations under the License. -->


    <hazelcast

            xsi:schemaLocation="http://www.hazelcast.com/schema/config hazelcast-config-3.0.xsd"

            xmlns="http://www.hazelcast.com/schema/config" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

            <group>

                    <name>orientdb</name>

                    <password>orientdb</password>

            </group>

            <properties>

                    <property name="hazelcast.local.localAddress">52.1.88.217</property>

            </properties><!-- CURRENT INSTANCE'S PUBLIC IP ADDRESS-->

            <network>

                    <port auto-increment="true">2434</port>

                    <public-address>52.1.88.217</public-address>  <!--CURRENT INSTANCE'S PUBLIC IP ADDRESS-->

                    <join>

                            <multicast enabled="false">

                                    <multicast-group>235.1.1.1</multicast-group>

                                    <multicast-port>2434</multicast-port>

                            </multicast>

                            <aws enabled="false">

                                    <access-key>BBBBWIHNKSTAAAAAAAA</access-key>

                                    <secret-key>saadfcd/cadsf13edscdRUNqO883asdfc23fad</secret-key>

                                    <region>us-west-2</region>

                                    <region>us-east-1</region>

                                    <security-group-name>launch-wizard</security-group-name>

                            </aws>

                            <tcp-ip enabled="true">

                                    <member>52.26.5.58:2434</member> <!-- Webserver1 IP -->

                                    <member>52.26.71.55:2434</member><!-- Webserver2 IP-->

                                    <member>52.26.86.254:2434</member><!-- Webserver3 IP-->

                            </tcp-ip>

                    </join>

            </network>

            <executor-service>

                    <pool-size>16</pool-size>

            </executor-service>

    </hazelcast>
-----------------------------------------------------------------------
    -In the above xml file, inside network -> Join, set either multicast or aws or tcp-ip enabled=true and the rest false. In the above case I have set tcp-ip to true and have specified the member nodes' IP Addresses.

    -If you have selected <aws enabled="true">, set your access key and secrety key (configured on AWS)

Once configured, you are good to start the distributed database. 

    -Head to OrientDB/bin. Fire up ./dserver.sh

    -In case this is your first time, you will be asked to set a node name. Please enter a name that is meaningful (just like programming variables!). This is later used to set clusters and will be helpful for setting up replication and sharding.

    -Set a password. 

    -Your distributed database should start up! In case it doesn't please try to add all the necessary hazelcast file to your OrientDB/lib. You can find the files here : http://hazelcast.org/download/

    -Now you have the distributed databases set up! 

    -If you want to change configuration of individual databases head to your OrientDB/databases/xyz. Edit the distributed-config.json. You can set your database to be asynchronous/synchronous here. Also you can configure sharding here, which cluster goes to which node (wrt nodename!!)

Setting OrientDB to work with jMeter. 

    -Download and install jMeter [ http://jmeter.apache.org/download_jmeter.cgi ]

    -In your jMeter home folder, navigate to /lib. Copy the JDBC driver of OrientDB here. 

    -Create a new *.jxm file, which will be your jmeter test file. 

    -To start jMeter testing, move to the bin folder and execute

    ./jmeter -n -t <path of .jxm file> -l <path of listener file, where results will be stored>


