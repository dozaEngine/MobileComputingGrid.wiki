Mobile Computing Grid
An Android API for Mobile Ad-Hoc Networking

 
Jorge Arce Mendoza
CSE 534: Advanced Networks
Arizona State University
Tempe, AZ USA
Email: jamendo2@asu.edu

 
Abstract— With the evolution of high-performance multi-radio smartphones, Mobile Computing Grid (MCG) formation becomes an attractive solution for enhancing the availability of mobile ad-hoc parallel computation. Although MCG platforms have been widely studied within the last few years, the majority of the literature is confined to new theoretical proposals and do not consider implementation challenges. In this paper the implementation of a proof-of-concept Android API that support the development of distributed compute intensive applications is introduced. The API provides platform functionality of establishing an ad-hoc network using Wi-Fi Direct protocol and identifying cluster nodes for task execution. Network computational resources are characterized for optimal task execution to balance cluster resource usage. Experiments were created to exhibit the most recent updates to the API, multi-threading and reliability. Results indicate that MCG is able to distribute multi-threaded tasks for significant application speedup and complete all distributed tasks reliability. 
Keywords—Ad-Hoc; Mobile Computing Grid; Android; Application Programming Interface; Mobile Cluster; Mobile Node; Task; Sockets;

I.	INTRODUCTION
With the ubiquity of smartphones and the continual improvements of the processors in mobile devices, there is availability of high-performance multi-core devices that can use various networking protocols. Mobile developers have made more compute intensive applications to take advantage of the ever-improving resources of mobile devices. These applications have become highly parallelized to make use of the additional cores. These applications can be spread across various threads on different nodes in a Mobile Computing Grid to provide additional resources to the application. 
Mobile Computing Grids (MCGs) can be defined as a hybrid computing cluster comprised of heterogeneous mobile devices that are connected via wireless links, as shown in Figure 1. Parallelized compute-intensive applications can make use of the additional resources provided by an MCG as opposed to only running locally. Applications can also leverage the various sensors throughout the network to collect information. 
In recent theoretical studies, [1], [3], [4], [5], the simulations provide insight on how to select the ideal cluster node to optimize the mobile ad-hoc networks. Selecting the node head is imperative to increasing the longevity and stability of the cluster. The aim of this paper is to leverage the theoretical results to create a realistic implementation of MCG using the network cluster paradigm. 
 
Figure 1 Mobile Computing Grid witn Node Characterization for Task Load Balance

To test our MCG offering, Ad-Hoc 10 (AH10), we developed a proof-of-concept application that would demonstrate the functionality and performance of our cluster. Our results indicated a significant speedup in performance by distributing the task optimally through MCG while also increasing reliability.
 
II.	BACKGROUND AND MOTIVATION
In this section, we discuss the background details that are needed to understand our MCG offering. 

A.	Mobile Cluster Application Cycle
The Mobile Cluster Application Cycle is shown in Figure 2. AH10 follows this application cycle to set up the computing cluster. The Application Cycle starts with a user logging into the application. This allows the application to verify the device owner. From there, the device owner is able to configure the amount of resources that will be allotted to the cluster. The next step sees the mobile device attempt to connect to the cluster. If there is no cluster, the device will create a new cluster. If there is an existing cluster, the device will connect to it. 
Once the cluster is setup, the cluster will request resources to complete the tasks. Once the resources are allocated, the tasks will be queued. If it is a valid queue, the task will be process and then the results will be posted. The cluster is now ready to handle a new task. 

B.	Basic System Components of the MCG
These are the basic components that are integral to the workings of a Mobile Computing Grid: 
•	Cluster Head: This is the mobile device that is selected as the group owner. The Cluster Head is in charge of assigning the tasks and then compiling the final results that are sent from the Cluster Nodes.
•	Cluster Node: This is a mobile device that has successfully registered and connected to the cluster. The Cluster Node will be sent tasks from the Cluster Head to complete. All Cluster Nodes are characterized by  computational capacity in terms of frequency, number of cores, and battery.
•	Cluster Network: The combination of the Cluster Head and its Cluster Nodes that are connected by the Wi-Fi Direct protocol.
•	Resource: Can be defined as the availability of core(s), time allocation, or sensor availability of a Cluster Node to be used by the Cluster Head.
•	Task: A process that is sent from the Cluster Head to the Cluster Node to be computed. All tasks are expected to be type-defined to provide balanced execution.
•	Task Queue: List of allocated tasks waiting to be executed on the Cluster Network.
•	User Application: An application that can use the MCG for distributed parallel computing.
•	Cluster Interface: The API that sits between the cluster network and the user application. The Cluster Interface is used for allocating resources, scheduling tasks, and compiling the results.

C.	Android Wi-Fi Direct API
The Android Wi-Fi Direct API was used in the initial step of creating the ad-hoc network cluster. This API allows users to directly connect to another Android device without the need for an intermediate access point. Wi-Fi Direct provides calls for device discovery and handles the network updates. A Wi-Fi connection was desired due to the increased distance provided over a Bluetooth connection.
III.	AD-HOC 10
Ad-Hoc 10 uses the Wi-Fi Direct API to establish client/server connections between the devices. During initial node registration, the Cluster Node sends the current battery charge, processor core count and frequency to the Cluster Head. The Cluster Head will then rank the node in relation to the other Cluster Nodes. The tasks are assigned to the various nodes using this ranking. The Cluster Nodes with more available compute power will get the more compute intensive tasks while the nodes with less compute power will get the least compute intensive tasks. The Cluster Head is in charge of maintaining the rankings and assigning the tasks to the Cluster Nodes. 
The task definitions are expected to inherit from the base Java Object class. The API then transmits and receives the tasks as Java Objects. This allows for a uniform communication channel for sending and receiving tasks to the middleware API. When the Java Object is sent to the Cluster Node, the node will run the task on all its available threads to maximize performance.

A.	Expected Cluster Resource - Dynamic
The application is to be implemented on both the Cluster Head and the Cluster Node so that the application is able to dynamically assign roles during the registration process. During the initial registration process of two nodes, one of them will be selected as the Cluster Head and the other will be set to a Cluster Node. All subsequent devices will be added as a Cluster Node. The application will update roles during the clusters topography changes (i.e. mobility and device energy level.
The Cluster Head is notified as soon as resources become available to the cluster allowing it to allocate resources in real time. These notifications happen dynamically during application runtime. This is necessary due to the ever-changing behavior of ad-hoc networks. The Cluster Interface notifies the Cluster Head application when the resources fluctuate as devices register and de-register from the cluster.

B.	Mobile Computing Grid (MCG) Android API
The Mobile Computing Grid API simplifies resource allocation to the user application by providing three active network interfaces:
•	ScheduleTask: Accepts a queued task in the form of a Java Object. The task is then transmitted over the network to the assigned Cluster Node.
•	ReceiveResults: Receives a computed task and the results in the form of a Java Object. The results are queued up for reception to the Cluster Head. 
•	AllocateNode: Updates the resource list provided to the Cluster Head. The Cluster Head can then select resources for task execution available from the resource list.
In Figure 3, the three aforementioned interfaces are used with the Cluster Network and the Cluster Interface. The Cluster Interface continuously updates the application on the Cluster Head with the available resources. The Cluster Head can begin execution by generating tasks and sending them to the Cluster Interface. The Cluster Interface will then send the tasks to the Cluster Network where they will be sent to their intended Cluster Nodes. Each Cluster Node will then execute the task and return the results to the Cluster Head via the Cluster Interface. The application’s execution is complete when all expected tasks return completed and non-expected events are handled.

IV.	IMPLEMENTATION
The Cluster Network uses the Android Wi-Fi Direct API to handle device  discovery and network updates.  WiFiServiceDiscoveryActivity is the Android Activity that makes the device discovery possible. An Android Broadcast registers with the activity and listens for other device broadcasts on the Wi-Fi Direct channel. The application must inherit this activity to be able to receive messages from the cluster network. These network messages will update the User Interface and display the application results. It is imperative that no computation is done on this activity thread. When the Cluster Head assigns a task, a new thread will handle the execution of this task. 

After the Wi-Fi Direct Protocol completes establishing a successful connection, the client and server sockets are used to transfer data between each node. The Cluster Head is selected by the Wi-Fi Direct Protocol. The Cluster Head will create a client socket thread for each new connection. The new client communication stream is handled by the ClusterConnect  class.

A.	ClusterConnect and TaskManager Classes
The ClusterConnect class implements the Java Runnable interface. On instantiation, it requires a valid socket and handle to the main activity. ClusterConnect objects allow the Cluster Interface to queue tasks for transmission and reception and are maintained by a linked-list. Each ClusterConnect object is paired with a TaskManager object. 
The TaskManager object is multithreaded and asynchronously handles tasks for transmission and reception on a First-Come-First-Serve basis. The ClusterConnect write function invokes the TaskManager who queues up the task and serializes it into a byte stream. This byte stream is then sent over the socket connection to the intended node. On reception, the TaskManager deserializes the byte stream into a task that is queued up for the application to handle. The received tasks can either be queued tasks for computation, completion results, or the client node heartbeat. The ClusterConnect class and the TaskManager class allow for safe decoupling between the application and the Cluster Network. The goal of the decoupling is to remove application latency from the Cluster Network and reduce overhead by only sending messages with a single task.

B.	Node Characterization
Each Cluster Node is characterized by its current battery charge, core count, core frequency, Wi-Fi RSSI, and relative mobility. This information allows the Cluster Head to intelligently divide the workload among the Cluster Nodes. The Cluster Nodes automatically send their node properties after establishing a connection.

C.	Reliability Algorithm
Ad-hoc networks are inherently unstable and mobile ad-hoc networks must deal with Cluster Nodes entering and exiting the Cluster Network. In order to ensure that all tasks are completed, we added a “heartbeat” to every Cluster Node. The heartbeat checks in with the Cluster Head every second. If the Cluster Head assigned a task to a Cluster Node that has missed an expected heartbeat, the Cluster Head will reassign the task to another free node. The results of this experiment will be shown in the Results Section.

V.	EXPERIMENTAL SETUP

A.	Prime Number Generator
We developed a simple Prime Number Generator to be our test workload. It is very scalable (change index) and highly parallel (send ranges to nodes). The Cluster Head application will see how many cores are available in the Cluster Network and divide the range by this number. Since higher ranges are more compute intensive, the Cluster Head will then send the highest range to the mobile device with the highest processor frequency.
For example, if a dual-core 1.5 Ghz device and a quad-core 2.0 Ghz device connect to the Cluster Head, we will divide the range by six since there are six available cores. We will then send the first third of the range to the 1.5 Ghz device and the send the next two-thirds to the 2.0 Ghz device. This algorithm provides a significant speedup that will be seen in the Results Section.

B.	Devices
In Table 1, the devices that were used for our experiments are listed along with a few of their properties. For all of the tests, the Samsung Galaxy S4 was used as the Cluster Head. For the experiments with only a single worked node, the Nexus 7 was used. In the two-node test, the Nexus 7 and the Motorola X were used. 

TABLE I. 	TABLE OF DEVICES USED IN EXPERIMENTS
Device Models	Processor Properties
	Cores	CPU Type	CPU Freq. (GHz)	OS Version
Samsung Galaxy S4	4	ARMv7	1.73	Android 4.4
Nexus 7 ASUS	4	ARMv7	1.51	Android 5.0
HTC Droid DNA	4	ARMv7	1.51	Android 4.4
Motorola X 2nd Gen	4	ARMv7	2.46	Android 5.0

C.	Test Cases
The experiments aimed to show the performance and reliability improvements of the API. The first set of experiments dealt with performance. One, two and three nodes were used to compute the prime numbers for three different ranges. These tests were each ran five times for both single-threaded and multi-threaded. 
The second set of experiments dealt with reliability. These experiments consisted of a cluster of a Cluster Head and two Cluster Nodes. The Cluster Network would be setup and then one Cluster Node would disconnect. The goal was to see if the Cluster Head would detect that a node was lost and reallocate the task to an available node.

VI.	RESULTS

In this section, the results of the experiments are presented.

A.	Performance Tests
The first test that was performed was to run the prime number generator across one, two and three node configurations using only one thread per node to ensure that our API was working as expected. In Figure 4, there is a significant improvement with each additional node added to the Cluster Network. There is a 39% speedup between one node and three nodes when they search for primes in the first 100,000 numbers.
  
Fig. 1.	Execution time of Prime Number Generator with a range of 100,000 across various node counts running single-threaded
The next tests were comparison tests between single-threaded and multi-threaded for different node counts. The average speedup between single and multi-threaded runs across various ranges and clusters sizes is 2.86 times faster using the multiple processor threads. In Figure 5, there is an average speedup of 2.29 times across the various ranges. In Figures 6 and 7, the speedup is 3.34 and 2.96 times respectively. The variation in the speed up between cluster sizes is due to the hybrid nature of the cluster and the test bench application.
 
Fig. 2.	Execution time of a Cluster Node with a Nexus 7
 
Fig. 3.	Execution time of a Cluster Node with a Nexus 7 and Motorola X
 
Fig. 4.	Execution time of a Cluster Node with a Nexus 7, Motorola X, and HTC DNA
The results showed that there was a downside to using more nodes. The more nodes that were used, the higher the total network latency was. In Figure 8, the network latency is relatively low with only one worker node. Each line in the graph represents a unique test setup using the thread mode (e.g. single or multi-threaded) and numbers searched (e.g. 100K) for 5 runs. There is one spike during Run 2 that can be attributed to the sporadic nature of mobile devices. In Figure 9, every run with three nodes had higher network latency than the tests with one node (outside of the spike).
 
Fig. 5.	Total Latency Observed for all test runs with one Cluster Node
 
Fig. 6.	Total Latency Observed for all test runs with three Cluster Nodes

B.	Reliability Tests
The Reliability tests consisted of creating a cluster with one Cluster Head and two Cluster Nodes. Once the Cluster Network was built, one Cluster Node would be disconnected indefinitely. Two different test cases were used for this experiment. Case 1 consisted of disconnecting the low CPU frequency node (Nexus 7) and Case 2 consisted of disconnecting the high CPU frequency node (Motorola X). The nodes were disconnected after the tasks had already been divided and queued but before they were executed. The Cluster Head would see that the node disconnected (via heartbeat) and reassign the task to the connected node once it completed its original task.
In Table 2, the results show what happens when one node drops off. The execution time is in line with the results for single-threaded one node applications. This shows that the reliability algorithm works. Before implementing the reliability algorithm, the Cluster Head would remain in an endless loop waiting for the disconnected node to complete its task. Additionally, the results also show how important CPU Frequency is to performance. Case 2 is much slower than Case 1 because the low frequency device is used in Case 2.

TABLE II. 	TABLE OF RELIABILITY RESULTS
Numbers Searched	Test Case Results
	Case 1 Average Execution Time (ms)	Case 1 STD	Case 2 Average Execution Time (ms)	Case 2 STD
100K	3856	46	4340	486
200K	12725	517	14379	45
500K	69532	1422	80992	142


VII.	FUTURE WORK
There can still be further improvements to increase performance after a node drops off the networks. The reliability algorithm can restructure the workload so that the new node only has to recompute from where the failed node stopped and does not have to recompute the whole task. Additional functionality to be added would deal with optimizations for battery saving and API for dynamic definition and execution of serialized objects. There are further experiments that we would like to test. We discussed the possibility of a two-hop ad-hoc network.

VIII.	RELATED WORK
In the MOSET Project [1], the simulation model is used to test the computation model of a Mobile Computing Cluster Kernel. The goal of this model was to integrate mobile devices with static wired nodes to create a mobile cluster. Various system parameters were defined and load performance was evaluated. Results showed up to a 9x speedup was achievable by using 16 heterogeneous mobiles nodes.
The authors of [2] implemented a Device-to-Device (D2D) communication model in conjunction with routing the cellular LTE base station data to an infrastructure-less Wi-Fi network. They provided a protocol to transfer Group Owners (GO) based on the RSSI to the LTE base station.
The authors of [3] show the performance of various formation algorithms. They used the Highest-Degree Heuristic and Lowest ID Heuristic algorithms. They also offered a Weighted Cluster Algorithm (WCA) that uses a learning automata based on node mobility. Simulation results show that WCA reduces overhead of using network affirmation packets to improve performance.
In [4], the authors propose the use of the Energy-Efficient Resource Allocation (EERA) algorithm with mobility prediction for cluster information (EERAC) in consideration for the advanced requirement of computation resources while nodes connect to a network. The authors use task type and any dependencies on the given task to assign optimal tasks. They also used Gauss Markov and reference Point Group Mobility Prediction algorithms to predict mobility of all the nodes in the network.
To improve reliability of resource allocation, [5] identified fault tolerant resource allocation schemes. Simulation studies conducted indicate that task replication provides superior reliability in MANET formations. It also identified that task replication does not completely bound network reliability for multiple failure cases.

IX.	CONCLUSION
This project shows an initial multi-threaded implementation of a Mobile Computing Grid API for Android. Theoretical research led to the design of the MCG middleware that allowed this project to come to fruition. The results indicated that MCG could serve as a novel building block for a scalable computing mobile network for parallelized group oriented task completion.

X.	ACKNOWLEDGEMENTS
The authors of this paper would like to thank Professor Violet Syrotiuk for her support and assistance throughout the duration of this project.

XI.	REFERENCES
[1]	 [1] Mohamed, M. A., A. Vijay Srinivas, and D. Janakiram. "Moset: An anonymous remote mobile cluster computing paradigm." Journal of Parallel and Distributed Computing 65.10 (2005): 1212-1222.
[2]	[2] Asadi, Arash, and Vincenzo Mancuso. "WiFi Direct and LTE D2D in action."Wireless Days (WD), 2013 IFIP. IEEE, 2013.
[3]	[3] Chatterjee, Mainak, Sajal K. Das, and Damla Turgut. "WCA: A weighted clustering algorithm for mobile ad hoc networks." Cluster Computing 5.2 (2002): 193-204.
[4]	[4] Haryanti, Sri Chusri, and Riri Fitri Sari. "Improving resource allocation performance in mobile ad hoc grid with mobility prediction." Intelligent Green Building and Smart Grid (IGBSG), 2014 International Conference on. IEEE, 2014.
[5]	[5] Haryanti, Sri Chusri, and Riri Fitri Sari. "Reliability of Resource Allocation in Mobile Ad Hoc Grid with Tasks Replication." Journal of Computers 9.2 (2014): 328-336.
[6]	[6] Botrel Menegato, Urbano, et al. "Dynamic clustering in WiFi direct technology."Proceedings of the 12th ACM international symposium on Mobility management and wireless access. ACM, 2014 

