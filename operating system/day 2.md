DAY 2
Program, Process and Process Memory Layout

1.1 What is a program?
Set of instructions

1.2 What is a process?
Instance of program in execution

1.3 Program vs Process
Property
Program
Process
Nature
Passive
Active
Contents
Instructions
Instructions and execution state
Location
Typically stored on disk
Uses virtual memory during execution
Lifetime
May exist indefinitely
Exists from creation to termination
PID
No
Yes
CPU allocation
No
When scheduled

1.4 Process memory layout



A. Text segment
Contains executable machine instructions of the program


B. Initialized data segment
Contains global and static variables with non zero initials

int a = 10;
static int b = 20;

C. BSS segment
They are unitialized or zero-initiated
int a;
static int b;
int c = 0;

D. Heap
Used for dynamically allocated memory.


E. Stack
Local automatic var,fuction call frames 
void function() {
    int x = 10;
    int y = 20;
}


1.6 Stack vs Heap
Parameter
Stack
Heap
Allocation
Generally automatic through function execution
Dynamic
Management
Compiler and runtime
Memory allocator
Access/allocation overhead
Generally low
Allocation may be more expensive
Lifetime
Associated with call frames
Until freed or reclaimed
Common problem
Stack overflow
Memory leak
Example in C
int x = 10;
malloc(100);

QUES
Ten independent processes execute the same program.
Each process requires:
Shareable read-only code: 8 MiB.
Private data: 3 MiB.
Private heap: 5 MiB.
Private stack: 1 MiB.
Calculate physical memory consumption assuming all specified pages are resident.




2.1 What is a process state?
Current execution status of a process during its lifetime

2.2 Five-state process model





A. New state
The process is being created

B. Ready state
The process is prepared to execute but is waiting for cpu allocation

C.Running state
The cpu is currently executing instructions belonging to the process

D. Waiting and blocked status
Process cannot continue until a particular event occurs

E.terminated state
Finished

2.5 Process scheduling queues
The operating system organizes processes according to their execution requirements.
A. Job queue
In classical scheduling terminology, it contains submitted jobs awaiting admission or being managed by the system.
B. Ready queue
Contains processes or threads eligible for CPU execution.
C. Waiting queues
Contain tasks blocked on particular events or resources.


2.6 Seven-state process model





3.1 What is a Process Control Block?
Kernel maintained data structure that stores information required to manage ,schedule and control a process

Why do we need a PCB?
Suppose three processes are executing on a single-core CPU.
P1 is currently executing.
P2 is waiting for CPU allocation.
P3 is waiting for disk I/O.
When the os stops p1 and starts p2 how does it remembers where p1 is stopped.
It preserves the necessary exe state and maintains the information about p1



A. Process identification
Every active process has identification information.
Field
Meaning
PID
Process ID
PPID
Parent Process ID
UID
User ID
GID
Group ID

B. Process state
Records information describing whether a process or task is running, ready, blocked, stopped or in another supported state.


C. Program Counter (PC)
The program counter identifies the instruction execution position.


D. CPU registers
The execution context includes registers such as:
General-purpose registers.
Stack pointer (SP).
Program counter (PC).
Status or flags register.
Floating-point and vector registers, when applicable.


E. CPU scheduling information
Stores or references information needed by the scheduler:
Process or thread priority.
Scheduling policy.
CPU affinity.
Queue information.
CPU-time usage.
Scheduling statistics.
F. Memory management information
Provides references to the process's memory-management structures, such as:
Virtual address-space descriptors.
Page tables.
Memory mappings.
Protection information.
3.3 Where is the PCB stored?
Protected kernel memory


3.7 PCB vs TCB
A Thread Control Block (TCB) stores information required to manage an individual thread.
PCB
TCB
Represents process-level information
Represents thread-level information
References process address space
References individual execution context
Manages shared process resources
Manages thread-specific execution state
Process identification
Thread identification
May reference multiple threads
Represents an individual thread


4.1 What is a scheduler?
A scheduler is an operating system component that selects processes or threads for admission, CPU execution or suspension according to particular policies.

Long-term scheduler
Job scheduler
Controls process admission.
Short-term scheduler
CPU scheduler
Selects the next task to execute.
Medium-term scheduler
Swapper
Manages process suspension and activation.

4.4 Degree of multiprogramming
The degree of multiprogramming is the number of processes kept in main memory in the classical multiprogramming model.


5.1 What is context switching?
Context switching is the mechanism of saving the execution state of one task and restoring the execution state of another task so that the CPU can switch between them.


5.5 What is a dispatcher?
A dispatcher is the operating system mechanism that transfers CPU execution control to the task selected by the CPU scheduler.
 What is dispatch latency?
The execution handover delay involved in stopping one task and starting another.

5.13 CPU affinity and cache locality
CPU affinity is the preference or restriction that a process or thread executes on certain CPU cores.
When a task resumes on the same core, some of its previous cache contents may still be available.


6.1 Process creation
OS creates a new envt for a program .


What is fork()?
Interface that creates a child process based on the calling process.
A successful fork() creates a child process. Both parent and child continue execution from the instruction following the call.
Return value
Meaning
fork() > 0
Parent process
fork() == 0
Child process
fork() == -1
Failed process creation

Ntotal = 2^n     where n is the no. Of forks called.
fork();
fork();
fork();

printf("OS\n"); 

What is cow?
Without copy-on-write, creating a child process could require immediately copying all its parent's private writable memory.
That would consume considerable time and physical memory.
Copy-on-write avoids unnecessary copying by initially sharing appropriate physical pages.

What is exec()?
The exec() family replaces the current process's program image with a new program.
It does not create a new process.
fork()
exec()
Creates a child process
Replaces current process image
Child receives new PID
PID remains unchanged
Successful call returns in parent and child
Successful call does not return to old program
Creates an initially similar address space
Loads a different program image
What is wait()?
The wait() family allows a parent process to obtain the termination status of a child process.


7.1 Zombie process
A zombie process is a terminated process whose exit status has not yet been collected by its parent or designated reaper.


7.3 Process reaping
Process reaping is the collection of a terminated child's exit status, allowing the remaining termination resources to be reclaimed.


7.4 Orphan process
An orphan process is a process whose parent has terminated while the process itself is still alive.



7.7 Daemon process
A daemon is a background process that provides services without requiring continuous direct interaction with a user.

