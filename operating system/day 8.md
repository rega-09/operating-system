DAY -8

Virtual Memory Fundamentals

1. What is Virtual Memory?
Is a memory management technique that provides each process with a logical address space independent of the physical ram installed in the computer
￼


2. Why do we need Virtual Memory?
* Execute programs larger than physical memory, subject to system backing and resource limits.  
* Improve multiprogramming.  
* Provide isolated address spaces.  
* Load only required portions of programs into RAM.  
* Allow efficient sharing of libraries and other memory regions.  
* Reduce unnecessary memory allocation and I/O.  
\
Demand Paging and Page Fault Handling
1. What is Demand Paging?
Is a virtual memory technique in which a page is loaded into physical memory only when the process actually requires it .


2. Demand Paging vs Pre-Paging
Parameter	Demand Paging	Pre-Paging
Page loading	When required	Before anticipated use
Initial loading time	Generally lower	Potentially higher
Unnecessary page loading	Reduced	Possible
Initial page faults	Potentially higher	Potentially lower
Memory requirements	Based on actual demand	Based on predicted demand



3. What is a Page Fault?
Is a hardware generated exception that occurs when a memory access cannot proceed using the current page mapping or permissions.


4. Page Fault Handling Process

￼
￼


￼

￼



FIFO Page Replacement


1. What is Page Replacement?
When a page fault occurs and no free physical frame from his available, the os must select an existing page to remove from memory 

The selected page is called the victim page.


2. What is FIFO Page Replacement?
Replaces the page that has been present In physical memory for the longest time, regradless of how recently or frequently it has been accessed.


6. Major Disadvantage — Belady's Anomaly
Normally, increasing the number of physical frames is expected to reduce page faults.
However, FIFO can produce more page faults when the number of frames increases.
This phenomenon is known as Belady's Anomaly.


What is Optimal Page Replacement?
Optimal Page Replacement replaces the page that will not be used for the longest period of time in the future.


Least Recently Used (LRU)
Least Recently Used is a page replacement algorithm that replaces the page that has not been accessed for the longest period of time in the past.


1. What is Thrashing?
Thrashing is a condition in which a system spends excessive time handling page faults and transferring pages between physical memory and backing storage instead of executing useful instructions.
Question	Answer
What is thrashing?	Excessive paging with very little useful execution
Does increasing multiprogramming always improve CPU utilization?	No
What is a working set?	Distinct pages accessed within a recent reference window
Who proposed the Working Set Model?	Peter Denning
What happens when total working set demand exceeds frame capacity?	Risk of thrashing
Does a working set count duplicate page references?	No
How does PFF control thrashing?	Adjusts allocation based on page fault rate
Can increasing RAM reduce thrashing?	Yes
Can reducing multiprogramming reduce thrashing?	Yes
