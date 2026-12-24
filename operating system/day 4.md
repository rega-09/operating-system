DAY 4
1.1 What is CPU scheduling?

Through this os selects an unable process or thread for execution on an available cpu.


1.2 Objectives of CPU scheduling
A scheduling algorithm generally attempts to:
* Maximize CPU utilization.
* Maximize throughput.
* Minimize waiting time.
* Minimize turnaround time.
* Minimize response time.
* Maintain fairness.
* Avoid starvation.
* Meet deadlines where required.
1.4 Important scheduling terminology

A. Arrival time
B. Burst time
C. Completion time
D. Turn around time = ct - at
E. Waiting time = tat - bt



Preemptive vs Non-Preemptive Scheduling
1. Non-Preemptive Scheduling
- [ ] Completes till execution
- [ ] Enters the waiting state for I/o
- [ ] Voluntary releases the cpu

examples:
* First Come First Serve (FCFS)
* Shortest Job First (SJF)
* Non-preemptive Priority Scheduling
* Highest Response Ratio Next (HRRN)



2.Preemptive Scheduling
* Examples:
* Round Robin (RR)
* Shortest Remaining Time First (SRTF)
* Preemptive Priority Scheduling

FCFS (First Come First Serve)
1. What is FCFS?
Whoever comes first is served first
￼
￼


Convoy Effect
When several short processes have to wait behind a long process to get cpu access

Shortest Job First (SJF)

Whichever has the smallest burst time is allowed the cpu and they are non-preemptive with nature.
A min-heap efficiently selects the smallest available burst time.

￼

Shortest Remaining Time First (SRTF)
It is the algo in which the cpu is allocated to the available process having the shortest time remaining cpu burst time.
It is preemptive in nature.


Round Robin (RR)
Round Robin is a preemptive CPU scheduling algorithm in which every process receives a fixed amount of CPU execution time called the time quantum (Q).
1. Working principle
* Processes are maintained in a FIFO ready queue.
* Each process executes for a maximum of one time quantum.
* If the process finishes within the quantum, it terminates (assuming a single CPU burst).
* Otherwise, it is preempted and placed at the end of the ready queue
Priority Scheduling
In this each process is assigned a priority and the cpu is allocated to the available process having the highest priority



HRRN (Highest Response Ratio Next)

Highest Response Ratio Next is a non-preemptive CPU scheduling algorithm that selects the available process having the highest response ratio.
￼
4. Numerical 1 — HRRN scheduling
Difficulty 5/10
Process	AT	BT
P1	0	5
P2	1	8
P3	2	3
P4	4	2
Step 1: Time = 0
Only P1 is available.
\[ RR_{P1}=\frac{0+5}{5}=1 \]
P1 executes from 0 to 5.
Step 2: Time = 5
Calculate response ratios for every available process.
Process	WT	Calculation	RR
P2	4	(4+8)/8	1.5
P3	3	(3+3)/3	2
P4	1	(1+2)/2	1.5
P3 has the highest response ratio.
P3 executes from 5 to 8.
Step 3: Time = 8
Process	WT	Calculation	RR
P2	7	(7+8)/8	1.875
P4	4	(4+2)/2	3
P4 executes from 8 to 10.
Step 4: Time = 10
Only P2 remains.
\[ RR_{P2}=\frac{9+8}{8}=2.125 \]
P2 executes from 10 to 18.
Final Gantt chart
Process	CT	TAT	WT	RT
P1	5	5	0	0
P2	18	17	9	9
P3	8	6	3	3
P4	10	6	4	4
\[ AWT=\frac{0+9+3+4}{4}=\boxed{4} \]
\[ ATAT=\frac{5+17+6+6}{4}=\boxed{8.5} \]
\[ ART=AWT=\boxed{4} \]


Multilevel Queue and Multilevel Feedback Queue

Multilevel Queue Scheduling divides the ready queue into several separate queues based on process characteristics.
Each queue may have:
* Its own priority.
* Its own scheduling algorithm.
* Its own type of processes.
* ￼
