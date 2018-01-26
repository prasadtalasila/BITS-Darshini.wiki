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







