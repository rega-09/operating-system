
# Operating System Notes

[View my Apple Notes](https://www.icloud.com/notes/01fkjkd7Vj7ZIvh-RG3JXxr0A)







What is os?
Manages computer hardware ,allocates resources and provide services to applications programs



Concept 2: User mode vs kernel mode
User mode
Kernel mode
Restricted privileges
Elevated privileges
Applications execute here
Kernel code executes here
Cannot directly execute privileged instructions
Can execute privileged instructions
Restricted memory access
Can manage system memory
Application failure is generally isolated
Kernel failure may crash the entire system




Four independent processes spend 60% of their time waiting for I/O. Assuming their waiting states are independent and the CPU can execute whenever any process is ready, calculate CPU utilization.
Formula:
\[ U=(1-p^n)\times100 \]
Where:
\(p\) = probability of a process waiting for I/O.
\(n\) = degree of multiprogramming.
Solution:
U= (1-0.6^4)*100


1.2 Why do we need an operating system?
we need operating system because the guess if you are running vs code , Spotify and other things simultaneously then each system requires 	
Memory space.
Access to storage.
Access to input and output devices.
CPU processing time.the os decides :
Which device gets cpu time?
How much memory is allocated?
Which process can access a particiular file?
How are simultaneous resource requests handled?
How is one application protected from another?

1.3 Major functions of an operating system
Process management
Memory managementMemory management includes:
Memory allocation and deallocation.
Paging and segmentation.
Virtual memory.
Address translation.
Memory protection.
  
File management
Device management 
Security and protection 
Resource allocation


1.4 Program vs Process vs Thread
Property
Program
Process
Thread
Nature
Passive
Active
Execution unit
Example
Executable file
Running application
Execution flow within application
Address space
None of its own while inactive
Own virtual address space
Shares process address space
Execution state
No
Yes
Yes

1.5 Is an operating system really necessary?
Can a computer run without an operating system?
Yes.
A program can execute directly on hardware without a conventional operating system. This is known as bare-metal programming.
Bare-metal system
OS-based system
Program interacts more directly with hardware
OS provides hardware abstractions(like they don’t have to know how the things are actually present)
Often used in simple microcontrollers
Used in computers and smartphones
Usually fewer software layers
Multiple software layers
Programmer manages more hardware details
OS manages many resources
This is a common conceptual interview question.


1.6 Practical experiment

Since I use Mac:
Displays system and kernel information.
uname -a
Lists processes currently present on the system.
ps -A
Displays live process activity, CPU usage and memory statistics.
top
Press q to exit

Types of Operating Systems
2.1 Classification of operating systems
Batch OS
Multi-programming
Multi-tasking
Multi-processing
Time-sharing
Real-time OS
Distributed OS
Network OS
2.2 Batch Operating System
In a batch operating system, similar jobs are collected into batches and executed with little or no user interaction during execution.

2.3 Multiprogramming Operating System
Multiple programs are kept in main memory. When one process waits for I/O, the operating system can execute another ready process instead of keeping the CPU idle.


2.4 Multitasking Operating System
Multitasking allows multiple tasks to make progress concurrently by frequently switching CPU execution between them.
Multiprogramming vs Multitasking
Multiprogramming
Multitasking
Maximizes CPU utilization
Improves responsiveness
Multiple programs in memory
Multiple tasks make concurrent progress
Classically switches when a process blocks or finishes
May switch when a time quantum expires
Often associated with batch workloads
Usually associated with interactive workloads
2.5 Multiprocessing Operating System
Multiprocessing uses multiple processors or CPU cores to execute tasks.

This idealized maximum excludes parallelization overhead. WHEN N = INFINITE

2.6 Time-Sharing Operating System
A time-sharing operating system allows multiple users or interactive tasks to share computing resources by allocating CPU time among their processes.

2.7 Real-Time Operating System (RTOS)
A real-time operating system is designed to execute tasks within specified timing constraints.

2.8 Distributed Operating System
A dos manages a collection of networked computers and attempts to provide users with a unified system view

2.9 Network Operating System
A network OS provides services allowing distinct computers to communicate and share resources over a network.
Distributed OS vs Network OS
Distributed OS
Network OS
Aims for a unified system view
Machines remain individually visible
Resource location may be transparent
Users can explicitly access remote resources
Greater system-wide coordination
Each machine retains its own OS environment


The CPU remains idle only when all processes are waiting for I/O simultaneously.
{CPU Utilization}= (1-P1.P2.P3)*100 


3.1 What is a kernel?
The kernel is the core component of an operating system that manages hardware resources and provides essential system services to applications.

Operating System
Kernel
Complete system software environment
Core component of the OS
Includes kernel, system utilities and libraries
Manages essential system resources
May provide a graphical interface
Typically does not provide a user-facing GUI
Components may execute in user or kernel mode
Primarily executes in privileged mode
3.3 Types of kernel architecture
There are five important designs we will study:
Monolithic kernel.
Microkernel.
Hybrid kernel.
Modular kernel.
Exokernel.

3.4 Monolithic Kernel
In a monolithic kernel, most core operating system services execute within kernel space.
Advantages
Efficient communication between kernel components.
Generally lower inter-service communication overhead.
Good performance.
Disadvantages
A faulty kernel component may crash the entire system.
Weaker fault isolation between privileged components.
Large trusted codebase.
3.5 Microkernel
In a microkernel architecture, only a minimal set of essential functions executes in kernel space. Other OS services are moved into separate user-space processes.

Disadvantages
Additional IPC overhead may occur.
Communication can require additional context switches.
Coordination among separate services can be complex.
Parameter
Monolithic
Microkernel
Kernel size
Generally larger
Generally smaller
OS services
Mostly kernel space
Mostly outside the minimal kernel
Communication
Internal function calls
Primarily IPC between separate services
Performance overhead
Generally lower
Potentially higher
Fault isolation
Relatively weaker
Stronger between isolated services
Privileged codebase
Larger
Smaller
Example
Linux
MINIX 3
3.7 Hybrid Kernel
A hybrid kernel combines design principles associated with monolithic kernels and microkernels.

3.8 Modular Kernel
A modular kernel supports adding or removing certain kernel components dynamically.
These components are known as loadable kernel modules (LKMs).

3.9Exokernel
An exokernel is a research-oriented architecture that minimizes traditional hardware abstractions and securely multiplexes physical resources among applications.

ques
A monolithic kernel handles a request in 12 μs. An equivalent microkernel implementation performs the same computation but requires four additional IPC operations, each costing 3 μs.
Calculate the microkernel execution time and percentage overhead.
Formula:


Q2. Maximum throughput — Intermediate
A kernel processes a request in 8 μs. Another kernel processes the same request in 20 μs.
Assuming sequential execution and no idle time, determine their maximum throughput.
{Throughput}=frac{1}/{Time per request}

User Mode and Kernel Mode

4.1 Why do we need different modes?
Any application could potentially:
Access another application's private memory.
Disable hardware interrupts.
Modify operating system memory.
Take control of CPU scheduling.
Access restricted devices.4.2 Dual-mode operationThe two logical modes are:
User mode: Restricted execution privileges.
Kernel mode: Elevated execution privileges.

5.What is a system call?
A system call is a controlled mechanism through which a user-space program requests a service from the operating system kernel.
Whenever an application requires a service that is managed by the kernel, it can request that service through the system call interface.



Formula revision sheet
Concept
Formula
Simple returning system call mode switches
2N
Total processes after \(n\) unconditional successful forks
2^n
Newly created processes
(2^n-1
Execution time from clock cycles
T=C/f
Total system call overhead
T=Nt
Number of I/O calls under full-transfer assumptions
N=lceil D/Brceil|
Minimum buffer size
B=lceil D/{N_max}rceil
6.1 What is an interrupt?
An interrupt is a signal that requests the processor's attention, temporarily diverting its normal execution to handle an event.


6.2 Why are interrupts necessary?
Without interrupts, the CPU might need to repeatedly check whether a device requires attention.
This technique is called polling.

Polling
Interrupt
CPU actively checks device status
Device notifies the CPU
Frequent checking may waste CPU cycles
Generally efficient for infrequent events
Simpler control flow
Requires interrupt-handling mechanisms
Can provide low latency with frequent polling
Subject to interrupt-handling latency
Useful for high-frequency events
Useful for irregular events
6.4 Types of interrupts and exceptions

Hardware interrupt
Software interrupts ans system call instructions
Exceptions


6.5 What is an Interrupt Service Routine (ISR)?	an isr is responsible for handling certain kind of interrupt


Some important formulas

Table size = no of entries * entry size

Advanced numerical — Polling vs Interrupt
A processor operates at 2 GHz.
One polling operation consumes 200 CPU cycles.
The device is polled 50,000 times per second.
One interrupt consumes 2,000 CPU cycles.
The device generates 1,000 events per second.
Determine which mechanism consumes less CPU time, and calculate the break-even event frequency.


Note : relevant priority and masking rules

7.1 What is booting?
Booting is the process of initialising computer hardware , loading the os kernel into memory and preparing the system for execution.

7.2 complete booting process

POWER ON
|
FIRMWARE
|
HARDWARE INITIALISATION
|
BOOT DEVICE SELECTION
|
BOOTLOADER
|
KERNEL INITIALISATION
|
USER SPACE INITIALISATION
|
LOGIN

7.3 BIOS — Basic Input/Output System
Traditional firmware responsible for initialising hardware and starting the boot process
Where is BIOS stored?
In non-volatile memory, traditionally ROM and, in modern implementations, rewritable flash memory.


