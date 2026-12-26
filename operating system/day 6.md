DAY -6

Deadlock Fundamentals

1.WHAT IS DEADLOCK?

In which one resource waits for the other resource to gets free indefinitely
￼


3. Four Necessary Conditions of Deadlock
A. Mutual exclusion
At lease one resource should be non sharable , meaning only one process can use a particular instance at a time.

B. Hold and wait
A process holds at least one resource while waiting for additional resource held by other porcess.

C. No preemption

D. Circular wait
A chain of processes exist in which each process waits for a resource held by the next process.



Deadlock vs Starvation vs Livelock
Deadlock
Processes are blocked and cannot proceed.
Starvation
One process is repeatedly denied resources.
Livelock
Processes remain active but make no useful progress.
Parameter	Deadlock	Starvation	Livelock
Affected processes	Blocked	Indefinitely delayed	Active
Useful progress for affected processes	No	No	No
Other processes may execute	Yes	Yes	Yes
Main cause	Unresolved dependencies	Unfair allocation	Repeated reactive behavior
Example	Circular lock dependency	Unfair priority scheduling	Repeatedly releasing and retrying locks



6. Methods for handling deadlocks
Method	Working principle
Prevention	Eliminate at least one Coffman condition
Avoidance	Allocate resources only when the resulting state is safe
Detection	Identify deadlocks after they occur
Recovery	Terminate processes or reclaim resources to resolve deadlocks
Ignorance	Do not implement comprehensive deadlock handling for the relevant resources



Resource Allocation Graph (RAG)
RAG  is a directed graph that represents the allocation of resources to processes and the requests made by the processes for additional resources
   						G = (V+E)

￼


4. Cycle detection rules
These three rules must be learned by heart.
Condition	Conclusion
No cycle in RAG	No deadlock
Cycle, single instance per resource type	Deadlock
Cycle, multiple instances per resource type	Deadlock may or may not exist
8. RAG and Deadlock Avoidance
1. Claim edge Process may request a resource in the future.  
2. Request edge Process actually requests the resource.  
3. Assignment edge Resource is granted only if the allocation passes the avoidance check.  
4. Claim edge Process releases the resource, restoring its potential claim.  
Deadlock Prevention
It is a techniques which ensures that deadlock cannot occur by eliminating at least one of the four necessary coffman conditions.

 2. Preventing Mutual Exclusion
Make resources shareable wherever possible, rather than assigning them exclusively to individual processes.

3. Preventing Hold and Wait
A process must not hold one resource while waiting for another.

4. Preventing No Preemption
Allow certain resources to be forcibly reclaimed from processes under controlled conditions.


5. Preventing Circular Wait
Most important prevention technique
Assign a unique numerical order to all resource types.


0. Deadlock Prevention vs Deadlock Avoidance
Parameter	Prevention	Avoidance
Approach	Eliminate a necessary condition	Avoid unsafe resource allocations
Nature	Restrictive	Adaptive
Resource utilization	Often lower	Potentially higher
Maximum future demand information	Not always required	Generally required
Runtime safety check	Not generally required	Required
Example	Global resource ordering	Banker's Algorithm


Deadlock Avoidance

1. What is Deadlock Avoidance?
Deadlock avoidance is a technique in which the operating system examines the consequences of a resource allocation before granting it.
￼
A. Safe state
If there exists at least one sequence in which every process can obtain its remaining max resource requirements, complete execution and release its resources

B. Unsafe State
A system is in an unsafe state if no safe sequence exists under the declared maximum resource requirements.

C. Deadlocked State
A system is deadlocked when a group of processes cannot proceed because their resource dependencies cannot be resolved.


Banker's Algorithm
Banker's Algorithm is a deadlock avoidance algorithm introduced by Edsger Dijkstra that checks whether granting a resource request will leave the system in a safe state
￼

Deadlock Detection and Recovery


Deadlock Detection?

Deadlock detection is a technique in which the operating system allows resource allocation without strictly preventing deadlocks and periodically checks whether a deadlock has occurred.

2. Deadlock detection techniques
Resource configuration	Detection technique
Single instance per resource type	Wait-for Graph
Multiple instances per resource type	Matrix-based detection algorithm
￼
4. Detection algorithm for multiple resources
The detection algorithm is similar to Banker's Safety Algorithm, but there is one fundamental difference.
It uses the actual outstanding Request matrix instead of the Need matrix.
Data structures
Data structure	Meaning
Available	Currently available resources
Allocation	Resources currently held by processes
Request	Additional resources currently requested
Work	Temporary available resources
Finish	Detection status of each process


7. Deadlock Recovery
A. Process Termination
B. Resource Preemption


Parameter	Banker's Algorithm	Detection Algorithm
Purpose	Avoid future deadlock	Detect existing deadlock
Matrix used	Need	Request
Maximum demand required	Yes	No
Execution	Before granting requests	After allocation
Identifies	Safe and unsafe states	Deadlocked processes
Standard matrix algorithm complexity	O(n²m)	O(n²m)
