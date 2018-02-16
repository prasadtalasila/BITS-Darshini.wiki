Interpretation of JProfiler Result

The following are the available options.

1.)	Telemetries

a.)	Overview:
Minimized graphs of all telemetry options.

[[img/Overview.png]]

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
[[img/LiveMemory.png]]

b.)	Recorded Objects:
Shoes dynamic memory instances of recorded objects.
[[img/RecordedObjects.png]]

c.)	Allocation call tree:
Memory allocations of a class or package can be viewed.
[[img/AllocationCallTree.png]]

d.)	Allocation Hot spots:
Methods/Classes taking more memory are shown above.
[[img/AllocationHotspots.png]]

e.)	Class Trackers:
Tracks memory usage of a particular class per unit time.

3.)	Heap Walker:
Tells in an overview about
1.)	Largest classes by size per time.
2.)	Largest objects by size per time.

4.)	CPU Views:
a.)	Call tree:
Give time taken by classes to call methods.
[[img/CallTree.png]]

b.)	Hot Spots:
Shows which object/Method takes maximum execution time.
[[img/HotSpots.png]]

c.)	Call graph

d.)	Method statistics:
Shows the time statistics of all called methods.
[[img/MethodStatics.png]]

e.)	Complexity Analysis:
Analyse the time complexity.

f.)	Call tracer (Uses excessive memory)
5.)	Threads
[[img/ThreadHistory.png]]

An essential link for more details: https://www.ej-technologies.com/products/jprofiler/features.html