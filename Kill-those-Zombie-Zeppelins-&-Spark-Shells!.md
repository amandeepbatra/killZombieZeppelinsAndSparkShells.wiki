# Problem Statement: 

* We have a long running EMR 4.2 cluster on which we run Spark jobs. 
* We observed that the EMR Master memory usage exceeded 85% threshold.  
* Also on Hadoop Web UI, the yarn queues did not showed 100% cluster utilisation but we were unable to schedule more jobs. 

# RCA: 

* We use spark shells and Zeppelin for integration testing which has excellent built in support for Apache Spark. 
* Observed that when the Spark shells and Zeppelins become idle (after running the job) they did not showed up on Hadoop Web UI 
* But the zombie Spark shells and Zeppelins were hogging driver memory on EMR Master which was visible using ps -ef command 
* May be Zeppelin 0.6.1 is more stable and resolves this issue

# Solution:

* Detectability : Hadoop Yarn exposes an Rest API through which we can find out all the currently running applications in the non-production queue and store the application id, application name in a file
* We could find currently running spark shells using ps -ef command and extract the name parameter from the spark-submit command and match it it exists in currently running applications, if not kill it.
* We could find currently running Zeppelins using ps -ef command but there was no name parameter instead there was a coordinatorId which matches with the Spark History server Environment tab java.command arguments, so invoked the same to detect the matching running Zeppelin Applications 

# Implementation:

* Python has a very good support for JSON parsing and since YARN Rest API response was JSON so wrote a python script to invoke the same to dump the current running apps in non-production queue
* Created a cron job which runs killZombiesSparkShellsZeppelins.sh every 10 minutes
* killZombiesSparkShellsZeppelins.sh detects and kills zombie Zeppelins and Spark Shells 

