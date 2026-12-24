DAY 3

1.1 What is a thread?
It is an independent flow of execution within a process.

Every thread normally has its own:
* Thread ID.
* Program counter.
* CPU registers.
* Stack.
* Execution state.
* Thread-local storage.

1.2 Why do we need threads?
Imagine you are using a web browser.
The browser might need to:
* Handle user interaction.
* Download files.
* Communicate over the network.
* Render content.
* Play audio or video.
A multithreaded design allows multiple execution flows to handle different activities without necessarily blocking the entire application.


1.4 Process vs Thread
Parameter	Process	Thread
Definition	Resource-owning execution environment	Execution flow within a process
Address space	Normally separate	Shared with other threads in its process
Creation overhead	Generally higher	Generally lower
Context-switch cost	Often higher	Often lower within the same process
Communication	Usually requires IPC mechanisms	Can communicate through shared memory
Isolation	Stronger	Weaker within the same process
Failure impact	Often isolated to that process	May affect the entire process
Stack	Main thread has its stack	Each thread has its own stack
Identification	PID	Thread ID


2.1 Types of threads
User level thread
Kernel level thread


2.2 User-Level Threads (ULT)
Whose execution context is primarily managed vy a user space lib or runtime rather than directly by os kernel 

The runtime is responsible for:
* Thread creation.
* Thread scheduling.
* Saving and restoring thread context.
* Thread termination.
* Thread synchronization.

2.3 Advantages of User-Level Threads
A. Faster context switching
B. Lower management overhead
C. Custom scheduling
D. Lightweight execution contexts


2.5 Kernel-Level Threads (KLT)
Whose execution context is directly recognised , managed and scheduled by the os kernel
The kernel maintains information such as:
* Thread ID.
* Execution state.
* Registers.
* Scheduling priority.
* CPU affinity.
* Stack and execution-context information.
NOTE:a kernel level thread does not necessarily execute it s application code in kernel mode. Its scheduling and management are performed by the kernel , but ordinary application instructions still execute on user mode .

2.6 Advantages of Kernel-Level Threads
A. Independent scheduling
The kernel can schedule individual threads independently.
B. Better blocking behavior
If one thread blocks, other runnable kernel threads within the same process may continue executing.
C. True parallelism
Threads can execute simultaneously on separate CPU cores.
D. Kernel-managed resource accounting
The operating system can maintain scheduling, execution and resource information for individual threads.



2.8 ULT vs KLT
Parameter	User-Level Threads	Kernel-Level Threads
Managed by	User-space runtime	OS kernel
Creation	Often cheaper	Generally more expensive
Context switching	Can occur in user space	Involves kernel scheduling
Kernel visibility	Individual ULTs may be invisible	Individually recognized
Scheduling	Runtime policy	Kernel policy
Blocking	May block all ULTs sharing one KLT	Other independent KLTs can continue
Multicore parallelism	Depends on underlying KLT mapping	Supported
Kernel metadata	Less per ULT	Required for each KLT
Custom scheduling	Easier at runtime level	Governed by kernel mechanisms


3.1What is a multithreading model?
It defines the relationship between the user level thread and the kernel level thread responsible for their execution

There are four important models:
1. Many-to-one.
2. One-to-one.
3. Many-to-many.
4. Two-level model.
5. ￼
6. 

3.5 Two-Level Model
The two-level model is a variation of the many-to-many model that additionally permits certain user-level threads to be permanently bound to individual kernel threads.



4.1 What is concurrency?
Is the ability of a system to manage multiple taks that make progress over overlapping periods of time


4.2 What is parallelism?
Parallelism is the simultaneous execution of multiple tasks or operations.


4.4 Types of parallelism
A. Data parallelism
Data parallelism divides a large dataset into smaller subsets and performs similar operations simultaneously on different subsets.


B. Task parallelism
Task parallelism divides a workload into different tasks that can execute simultaneously.


6.1 What is IPC?
Inter-Process Communication (IPC) is a collection of mechanisms that allow independent processes to exchange data, coordinate activities and synchronize execution.


6.2 Independent vs Cooperating Processes
Independent process	Cooperating process
Does not depend on another process's execution or data	Exchanges information or coordinates with other processes
May execute independently	May require synchronization
IPC not necessarily required	IPC often required



6.6 Shared Memory vs Message Passing
Parameter	Shared memory	Message passing
Communication	Common memory region	Explicit messages
Data copying	Often fewer copies	May require copying
Kernel involvement	Mainly establishment and coordination	Often involved in communication
Synchronization	Usually application-managed	May be incorporated into communication
Isolation	Shared region	Typically stronger separation
Large-data transfer	Often efficient	Potentially higher copy overhead
Distributed communication	Not ordinary local shared memory	Supported through suitable mechanisms
Examples	mmap, POSIX shared memory	Pipes, message queues, sockets

6.9 Buffering in IPC

A. Zero capacity
No messages can wait in the communication buffer.
Sender and receiver generally need to rendezvous.

B. Bounded capacity
The communication buffer has a finite capacity of \(n\) messages.
The sender may continue until the buffer becomes full, at which point a send may block or fail depending on the interface.

C. Unbounded capacity
An idealized model in which the communication queue has unlimited capacity.
The sender does not wait because of queue capacity under this model. Real systems have finite resources.

￼


2. Message passing with multiple copies
A message of size 8 MiB is transferred using conventional message passing that requires two complete memory copies.
Memory-copy throughput is 2 GiB/s.
Each send and receive system call adds 5 μs of fixed overhead.
Calculate total communication time.
￼
