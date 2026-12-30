DAY-10


Disk Structure and Storage Fundamentals


1. Structure of a Hard Disk Drive (HDD)
An HDD is a secondary storage device that stores data magnetically on rotating platters.

Component	Function
Platter	Circular magnetic storage medium
Track	Concentric circular path on a recording surface
Sector	Subdivision of a track
Read/write head	Reads and writes magnetic data
Spindle	Rotates the platters
Actuator	Moves the read/write heads
Cylinder	Collection of tracks at the same radial position across recording surfaces


￼
￼
1. What is Disk Scheduling?
Disk scheduling is the mechanism used by the operating system to determine the order in which pending disk I/O requests are serviced.
Its major objectives are:
* Minimize seek time.  
* Reduce disk head movement.  
* Improve throughput.  
* Reduce average waiting time.  
* Maintain fairness among requests  
2. What is FCFS Disk Scheduling?
First Come First Serve services disk requests in the order in which they arrive.
It follows the FIFO principle, regardless of the current disk head position or distance to the requested cylinder.
￼
￼




1. What is SSTF?
Shortest Seek Time First is a disk scheduling algorithm that selects the pending request requiring the smallest seek time from the current disk head position.
In standard numerical problems, seek time is assumed to increase with head movement, so SSTF selects the nearest cylinder.
Current head	Selected request	Movement
53	65	12
65	67	2
67	37	30
37	14	23
14	98	84
98	122	24
122	124	2
124	183	59


￼



1. What is SCAN?
SCAN is a disk scheduling algorithm in which the disk head moves in one direction, services all pending requests along its path, reaches the disk boundary and then reverses its direction.
It is also known as the Elevator Algorithm, because its movement resembles an elevator serving floors while moving upwards and downwards.
￼


￼



1. What is C-SCAN?
Circular SCAN is a disk scheduling algorithm that services requests in only one direction.
When the disk head reaches one boundary, it returns to the opposite boundary without servicing requests during the return journey.
￼
￼





1. What is LOOK?
LOOK services requests in one direction until the last pending request in that direction is reached. It then reverses direction and services the remaining requests.
Unlike SCAN, it does not unnecessarily travel to cylinder 0 or the maximum cylinder.
￼

￼

￼



RAID


1. What is RAID?
RAID is a storage technology that combines multiple physical disks into a single logical storage unit to improve one or more of the following:
* Read and write performance  
* Data reliability  
* Fault tolerance  
* Storage availability  
* ￼


￼







RAID 2, 3 and 4
These are comparatively less important for modern company interviews.
Level	Technique
RAID 2	Bit-level striping with error-correcting codes
RAID 3	Byte-level striping with dedicated parity
RAID 4	Block-level striping with dedicated parity

￼
RAID 6 — Dual Distributed Parity
RAID 6 maintains two independent parity values per stripe.
* Minimum disks: 4  
* Can tolerate any two simultaneous disk failures.  
* Greater fault tolerance than RAID 5.  
* Higher small-write overhead.  
\[ \boxed{\text{Capacity}=(N-2)\times S} \]
￼
