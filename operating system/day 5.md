DAY 5

Race Conditions and Shared Resources

1. Why do we need process synchronization?
When multiple processes or threads access a shared resource concurrently , their execution may interfere with one another.
Process synchronisation is the coordination of concurrent process or threads to ensure correct access to shared resources.


2. What is a race condition?
when two or more processes or threads access and modify shared data at the same time, and the final result depends on which one executes first.
￼

5. Atomic vs Non-Atomic Operations
An atomic operation is an operation that appears indivisible to other concurrent execution contexts.
Atomic operations	Non-atomic operations
Appear indivisible	May involve multiple observable steps
Cannot expose intermediate states	Can expose intermediate states
Useful for synchronization	May require synchronization
Example: atomic fetch-and-add	Example: ordinary shared count++

￼

Critical Section Problem

1. What is a critical section?

Part of a program where a process or thread access a shared resource that requires that requires protection against conflicting concurrent sccess.

￼


3. Three conditions of the Critical Section Problem
1. Mutual exclusion: if process p1 is executing inside its critical section, no other process may simultaneously execute a conflicting critical section protected by the same sychronization.
2. Progress:if no process is in the critical section and some process wants to enter ,the selection of the next process must not be postponed indefinitely.
3. Bounded waiting: After a process requests entry into its critical section, there must be a finite bound on the number of times other processes can enter their critical sections before its request is granted.

Peterson's Algorithm
Is a software based synchronisation algorithm that solves the critical section problem for two concurrent porcesses

2. Shared variables
Peterson's algorithm uses two shared variables.

bool flag[2] = {false, false};
int turn;
* flag[i]: Indicates whether process Pi wants to enter the critical section.
* turn: Determines which process gets preference when both are interested.
Hardware Synchronization
Uses processor-supported mechanisms and atomic instructions  to coordinate concurrent processes and protect shared resources
1. Disabling interrupts.
2. Test-and-Set (TAS).
3. Compare-and-Swap (CAS).
2. Disabling Interrupts
On a single core system, kernel code can dissable interrupts to prevent interrupt driven preemption while executing certain critical sections.


3. Test-and-Set (TAS)
Test-and-Set is an atomic read-modify-write instruction that:
1. Reads the current value of a lock.
2. Sets the lock to true.
3. Returns the previous value
4. ￼

5. Compare-and-Swap (CAS)
Compare-and-Swap is an atomic instruction that compares a memory location with an expected value and modifies it only if they match.


7. Test-and-Set vs Compare-and-Swap
Feature	TAS	CAS
Atomic	Yes	Yes
Modification	Unconditionally sets lock	Updates conditionally
Expected value required	No	Yes
Mutual exclusion when used correctly	Yes	Yes
Bounded waiting in basic spinlock	Not guaranteed	Not guaranteed
Flexibility	Lower	Higher
Applications	Spinlocks	Locks, atomic counters, lock-free structures

Mutex and Spinlock

1. What is a Mutex?
Is a synchronisation mechanism that protects a shared resource by allowing only one thread or process to hold the lock at a time.
It has two fundamental operations:
* lock() — Acquire the mutex.
* unlock() — Release the mutex.
2. Ownership of a Mutex
The thread that acquires the mutex must release it.


3. What is a Spinlock?
A spinlock is a synchronization mechanism in which a waiting thread repeatedly checks whether a lock has become available.


5. When is a Spinlock better than a Mutex?
A spinlock may be preferable when:
* The critical section is very short.
* The lock holder is executing on another CPU core.
* Blocking and waking a thread would be more expensive than spinning.
A blocking mutex may be preferable when:
* The critical section is long.
* Many threads are competing.
* The lock holder may block or sleep.
* CPU resources are limited.
1. What is a Semaphore?
A semaphore is a synchronization mechanism that uses an integer-valued counter to control access to shared resources or coordinate the execution of concurrent processes.


2. Types of Semaphores
A. Binary Semaphore
A binary semaphore represents at most one available permit and is commonly used for mutual exclusion or event signaling.

semaphore S = 1;

wait(S);

// Critical section

signal(S);
Only one process can enter the protected critical section at a time, assuming correct use.

B. Counting Semaphore
A counting semaphore allows multiple processes to access a limited set of interchangeable resources.


3. Working of Wait and Signal Operations
There are two common textbook representations of semaphores.
Model A: Non-negative permit counter
Conceptually:
wait(S) {
    while (S <= 0);

    S--;
}

signal(S) {
    S++;
}
The successful check-and-decrement must be atomic. A process waiting for a permit must not prevent other processes from performing signal().
In this model, the available permit count never becomes negative.
Model B: Blocking semaphore with signed counter
wait(S) {

    S.value--;

    if (S.value < 0) {
        // Add process to waiting queue
        block();
    }
}
signal(S) {

    S.value++;

    if (S.value <= 0) {
        // Remove process from waiting queue
        wakeup();
    }
}
The semaphore state updates and queue management must be synchronized atomically to avoid race conditions.
￼


Dining Philosophers Problem

The Dining Philosophers Problem is a classical synchronization problem introduced by Edsger Dijkstra to demonstrate the difficulties of allocating shared resources among concurrent processes.

Consider:
* Five philosophers sitting around a circular table.
* Five forks, one between each pair of adjacent philosophers.
* Each philosopher alternates between thinking and eating.
* A philosopher requires both adjacent forks to eat.
￼

2. Rules of the problem
1. A philosopher can think without any forks.
2. A philosopher requires both adjacent forks to eat.
3. A fork can be held by only one philosopher at a time.
4. Adjacent philosophers cannot eat simultaneously.
5. After eating, a philosopher releases both forks.

The adjacent forks are calculated using:
\[ \boxed{F_i,\ F_{(i+1)\bmod N}} \]
Philosopher	Required forks
P0	F0, F1
P1	F1, F2
P2	F2, F3
P3	F3, F4
P4	F4, F0
The modulo operation ensures that the last philosopher's second fork wraps around to F0.
4. What is wrong with this solution?
It can cause deadlock.
Suppose all five philosophers acquire their first fork simultaneously.
* P0 holds F0 and waits for F1.
* P1 holds F1 and waits for F2.
* P2 holds F2 and waits for F3.
* P3 holds F3 and waits for F4.
* P4 holds F4 and waits for F0.
5. Solutions to the Dining Philosophers Problem
4. Solutions
Solution	Working principle
N − 1 philosophers	Restrict simultaneous competition to N − 1 philosophers
Asymmetric acquisition	Different philosophers acquire forks in different orders
Resource ordering	Always acquire the lower-numbered fork first
Central arbitrator	Allocate both forks together or neither
