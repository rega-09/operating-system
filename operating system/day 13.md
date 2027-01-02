DAY 13

Linux Architecture and Kernel Internals
￼


2. Linux Kernel Components
Component	Function
Process scheduler	Allocates CPU time
Memory manager	Manages physical and virtual memory
VFS	Provides a common file system interface
Networking subsystem	Handles network communication
IPC subsystem	Enables inter-process communication
Device drivers	Communicate with hardware
Security subsystem	Enforces protection policies


￼

Kernel type	Characteristics	Example
Monolithic	Most core OS services execute in kernel space	Linux
Microkernel	Minimal kernel, many services run in user space	MINIX 3, QNX
Hybrid	Combines aspects of monolithic and microkernel designs	Windows NT, Apple's XNU
Exokernel	Minimizes hardware abstractions and delegates resource management to library OSes	MIT Exokernel

5. Important Linux Directories
Directory	Purpose
/etc	System configuration
/home	User home directories
/dev	Device files
/proc	Virtual process and kernel information
/sys	Kernel and device information
/var	Logs and variable application data
/tmp	Temporary files
/boot	Boot-related files
/root	Root user's home directory


6. Important Linux Commands
Command	Purpose
uname -a	Kernel and system information
lsmod	List loaded kernel modules
dmesg	Kernel messages
ps	Process information
top	Process and resource monitoring
free -h	Memory utilization
df -h	File system disk usage
du -sh	Directory storage usage

Linux Boot Process

1. What is Booting?
Is the process of initialising computer hardware , loading the operating system kernel into ram and preparing the system for user interaction.

2. Linux Boot Sequence

￼
￼
3. BIOS vs. UEFI
BIOS	UEFI
Legacy firmware interface	Modern firmware interface
Traditionally uses MBR booting	Commonly uses GPT partitioning
Traditional 16-bit execution environment	Supports modern 32-bit or 64-bit environments
Limited boot capabilities	More flexible boot management
Does not natively support UEFI Secure Boot	Can support Secure Boot

fork(), exec(), wait() and exit()
1. Important Process System Calls
System call	Function
fork()	Creates a child process
exec() family	Replaces the current process image with another program
wait()	Waits for and collects a child's termination status
exit()	Terminates the process
getpid()	Returns current process ID
getppid()	Returns parent process ID

3. Process Creation Formula
For \(n\) consecutive unconditional fork() calls, assuming all succeed:
\[ \boxed{\text{Total processes}=2^n} \]
\[ \boxed{\text{New child processes}=2^n-1} \]


5. exec() Family
The exec() family replaces the current process's program image with a new program.
* Does not create a new process.  
* PID remains unchanged.  
* Replaces code, stack, heap and data segments.  
* A successful exec() does not return to the old program.  


6. wait() and exit()
* wait(): Allows a parent to collect a terminated child's status, blocking if necessary.  
* exit(): Terminates the current process and performs normal userspace cleanup.  


Zombie, Orphan and Daemon Processes

1. Zombie Process
That has completed execution, but its parent has not yet collected its termination status using wait() or an equivalent function.

￼

2. Orphan Process
An orphan process is a process whose parent terminates while the child is still alive.

￼


3. Daemon Process
A daemon is a background process that typically provides system or application services without requiring direct user interaction.
Daemon	Purpose
sshd	SSH connections
cron / crond	Scheduled tasks
httpd	Web server
systemd-journald	System logging

4. Zombie vs. Orphan vs. Daemon
Must learn by heart
Feature	Zombie	Orphan	Daemon
Execution status	Terminated	Alive	Typically alive
CPU consumption	None	Possible	Possible
Memory consumption	Minimal kernel metadata	Normal	Normal
Parent	Has not reaped child	Original parent terminated	Depends on service architecture
Purpose	Retains termination status	Continues execution	Provides background services
Harmful?	Large numbers can exhaust process-table resources	Generally no	Generally no

Virtualization and Hypervisors

1. What is Virtualization?
Is the technique of creating virtual versions of physical computing resources, allowing multiple isolated computing env to operate on the same physical hardware.

2. What is a Hypervisor?
A hypervisor, also called a Virtual Machine Monitor (VMM), is a software or firmware layer that creates, manages and isolates virtual machines.

￼



Containers, Docker, Namespaces and Cgroups

1. What is a Container?
Is an isolated execution environment that packages an application with its dependencies, libraries and configuration while sharing the underlying operating system kernel.


2. Containers vs. Virtual Machines
￼


4. Cgroups — Control Groups
Cgroups organize processes into groups and support resource accounting, limits and prioritization.
They can control resources such as:
* CPU time.  
* Memory.  
* Block I/O.  
* Number of processes.  

