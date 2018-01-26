Helpful notes on the use of JProfiler and VisualVM

**JPROFILER**


**HOW TO INSTALL JPROFILER**

Following is the link for downloading JProfiler : https://www.ej-technologies.com/download/jprofiler/files

Integrating Eclipse on the installation is recommended.

Select the trial version, by generating a key, which will work for free for 10 days.

**TO RUN USING ECLIPSE AS A RUNNING JVM** 

First, run the BITS-Darshini project onto Eclipse, by choosing a project from file. 

Second, open JProfiler and select 'attach to a running JVM' option. Select the running project. 

Select the instrumentation option for detailed information. The JProfiler starts profiling. 

Record the data for whatever option you want to install, and display the required results.

**TO RUN USING TOMCAT8.5 AS RUNNING JVM**  

1. Press Ctrl+O to open Start Center. Under New-Session tab select New Server Integration. 
[[img/start_center.png]]

2. Select Apache Tomcat 7.* option as your server.
[[img/server_name.png]]

3. Select Local mode from the next screen.

4. Now enter details of JVM, we are currently using Oracle JVM 1.8.0
[[img/jvm_vendor.png]]

5. Select the default option under Startup Mode.

6. Choose the local start script. Default location is /opt/tomcat/bin/startup.sh(Permissions must be provided to be able to access bin folder of tomcat directory)
[[img/start_script.png]]

7. Let the profiling port be default only unless you are already running some application on the port.

8. Check modifications and click on next.

9. Come to the last screen and click on finish.
[[img/finished.png]]

10. Choose Instrumentation option from the pop-up window.
[[img/instrumentation.png]]

11. Click on OK. Choose JVM exit action accordingly. Start the Profiler!
[[img/start_screen.png]]

# Keep the following points in mind to avoid errors. 
1. Make sure tomcat is not running before profiling.
2. Appropriate permissions are provided to bin and lib folder of tomcat directory.
 
 

***

The following are the available options.

1.)	Telemetries

a.)	Overview:
Minimized graphs of all telemetry options.

b.)	Memory:
Gives 
1.)	Total RAM committed
2.)	Used RAM(Blue)
3.)	Free RAM(Green)

c.)	Recorded Objects:
Gives the total number of objects per unit time. Blue shows array object. Green shows non-array object.

d.)	Recorded throughput:
Green shows total object freed per second. Blue shows total object created per second.

e.)	GC Activity:
Garbage cleaner -> cleans unrequired objects.

f.)	Classes:
Total number of working classes. Green shows Non-CPU-Profiled classes. Blue shows CPU- Profiled classes.

g.)	Threads:
Total number of running threads.
1.)	Green -> runnable threads
2.)	Red -> Blocked threads
3.)	Blue -> Threads in net I/O
4.)	Yellow -> waiting threads

h.)	CPU load:
Gives percentage CPU load per unit time.

i.)	Custom telemetric:
If some other stuff to be recorded. Can add other functions.

2.)	Live Memory
a.)	All Objects:
Shows dynamic memory instances and sizes.

b.)	Recorded Objects:
Shoes dynamic memory instances of recorded objects.

c.)	Allocation call tree:
Memory allocations of a class or package can be viewed.

d.)	Allocation Hot spots:
Methods/Classes taking more memory are shown above.

e.)	Class Trackers:
Tracks memory usage of a particular class per unit time.

3.)	Heap Walker:
Tells in an overview about
1.)	Largest classes by size per time.
2.)	Largest objects by size per time.

4.)	CPU Views:
a.)	Call tree:
Give time taken by classes to call methods.

b.)	Hot Spots:
Shows which object/Method takes maximum execution time.

c.)	Call graph

d.)	Method statistics:
Shows the time statistics of all called methods.

e.)	Complexity Analysis:
Analyse the time complexity.

f.)	Call tracer (Uses excessive memory)
5.)	Threads







