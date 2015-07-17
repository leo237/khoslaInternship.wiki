**Setting up and running jMeter.**

*   Download and install jMeter [ [](http://jmeter.apache.org/download_jmeter.cgi)http://jmeter.apache.org/download_jmeter.cgi ]
*   In your jMeter home folder, navigate to /lib. Copy the JDBC driver of OrientDB here. 
*   Create a new *.jxm file, which will be your jmeter test file. 
*   To start jMeter testing, move to the bin folder and execute

*   ./jmeter -n -t \<path of .jxm file\> -l \<path of listener file, where results will be stored\>

>The parameters are   
>-n : This will start jmeter in non-GUI mode.  
>-t : Specify the target jxm file   
>-l : Specify the listener file. This will store the results into this file  