Day 12 — Operating System Protection and Security


Protection vs. Security
Is the mechanism by which an os controls the access of users and processes to system resources.These resources include:
* CPU  
* Main memory  
* Files and directories  
* I/O devices  
* Processes  
* Network resources  
￼


2. What is Security?
Is the broader concept of protecting a computer system , its resorces and it s information against unauthorised access , modification ,disclosure and disruption
Security protects against threats such as:
* Malware  
* Unauthorized access  
* Data theft  
* Privilege abuse  
* Insider threats  
* Denial-of-service attacks  
* Information leakage  
3. Protection vs. Security
Feature	Protection	Security
Purpose	Control resource access	Protect the overall system
Scope	Specific resources and operations	Entire system
Focus	Access permissions and isolation	Threat prevention and mitigation
Mechanisms	Access matrix, permissions, memory protection	Authentication, encryption, monitoring
Example	Preventing unauthorized file modification	Preventing unauthorized system access

4. CIA Triad
A. Confidentiality
Ensures that information is accessible only to authorized entities.
Mechanisms:
* Encryption  
* Access permissions  
* Authentication
Example: Only authorized employees can read salary records.



B. Integrity
Ensures that information is not modified or destroyed without authorization.
Mechanisms:
* Access controls  
* Digital signatures  
* Authenticated integrity checks  
Example: A student cannot modify their examination marks without authorization.


C. Availability
Ensures that authorized users can access resources when required.
Mechanisms:
* Redundancy  
* Backups and recovery  
* Load balancing  
* Fault-tolerant systems  
5. Fundamental Principles of OS Protection
A. Principle of Least Privilege:grant each entity only the min permissions required to perform its task 
B. Fail-Safe Defaults
C. Complete Mediation
D. Separation of Privilege


7. What is privilege escalation?
Obtaining privileges beyond those originally assigned to an entity. Unauthorized privilege escalation is a security violation.






Protection Domains
1. What is a Protection Domain?
A protection domain defines the set of resources that a process can access and the operations it is permitted to perform on those resources.
￼



4. Types of Protection Domains
A. Static Protection Domain
A process remains associated with the same domain throughout its execution.


B. Dynamic Protection Domain
A process can switch between authorized protection domains during execution.


5. Domain Switching
Controlled transition of a process from one protection domain to another.


Access Matrix
1. What is an Access Matrix?
Model used by os to represent the access rights of different protection domains over system resources.

It is represented as a two-dimensional matrix.
* Rows: Protection domains or subjects.  
* Columns: Objects or resources.  
* Cells: Permitted operations.  
￼




3. Special Access Rights
Special right	Purpose
Copy	Grant a particular access right to another domain
Owner	Add or remove rights associated with an object
Control	Modify access rights belonging to another domain
Switch	Switch execution to another protection domain

Access Control List (ACL)

1. What is an ACL?
An Access Control List is a security mechanism that associates an object with a list of subjects and their permitted operations on that object.


4. Types of Access Control Lists
A. Allow-only ACL
Specifies which subjects are permitted to access an object.
For example:
User	Permission
Rahul	Read, write
Aman	Read
Others	None


B. Allow-Deny ACL
Contains entries explicitly permitting or denying operations.
User or group	Operation	Decision
Students	Read	Allow
Guest users	Write	Deny
Professors	Write	Allow

6. Linux Extended ACLs
Common POSIX-style ACL entries include:
Entry	Purpose
user::	Permissions of the file owner
user:name:	Permissions of a named user
group::	Permissions of the owning group
group:name:	Permissions of a named group
mask::	Maximum effective permissions for the group class
other::	Permissions of unmatched users

7. ACL Mask

The ACL mask defines the maximum effective permissions for:
* Named users  
* Owning group  
* Named groups  
It does not restrict:
* File owner entry  
* Others entry  
Formula
\[ \boxed{Effective\ Rights=Assigned\ Rights\cap Mask} \]
Consider the following ACL:
user::rwx
user:rahul:rwx
group::rwx
mask::r-x
other::---



Therefore:
Assigned:  rwx
Mask:      r-x
Effective: r-x
Rahul cannot write to the file through this named-user ACL entry.


Capability Lists
1. What is a Capability List?
Protection mechanism in which each domains maintains the list of collections of objects it is authorized to access , along with the permitted operations.


￼



￼



Authentication, Authorization and Accounting (AAA)

1. What is AAA?
* Authentication: Who are you?  
* Authorization: What are you allowed to do?  
* Accounting: What activities have you performed?  


6. Hashing vs. Encryption vs. Encoding
Another extremely important company-level question.
Feature	Hashing	Encryption	Encoding
Purpose	Produce a digest	Protect confidentiality	Change representation
Reversible	Not designed to be reversible	Yes, with appropriate key	Yes
Secret key required	Not for ordinary hashing	Yes	No
Example	SHA-256	AES	Base64


7. How Passwords Are Stored Securely
Passwords should not be stored as plaintext or protected merely through fast general-purpose hashing.
A secure password-storage mechanism normally uses:
* A unique random salt.  
* A dedicated password-hashing algorithm.  
* An appropriate computational or memory cost.  

Salt
A salt is a random, normally non-secret value combined with a password during password hashing.
\[ StoredHash=KDF(Password,Salt,Parameters) \]
￼

Privilege Management and Access Control Models

1. What is Privilege Management?
It is the process of assigning, controlling ,monitoring and withdrawing permissions granted to users, processes and applications.


Concept	Meaning
Privilege	Authority to perform a particular operation
Least privilege	Grant only necessary permissions
Privilege elevation	Obtaining additional authorized permissions
Privilege escalation	Gaining higher privileges, potentially without authorization
Privilege revocation	Withdrawing previously granted permissions
Privilege separation	Dividing privileged and unprivileged responsibilities
2. Access Control Models
Model	Full form	Based on
DAC	Discretionary Access Control	Object ownership
MAC	Mandatory Access Control	Central security policy
RBAC	Role-Based Access Control	Assigned role
ABAC	Attribute-Based Access Control	Attributes and conditions


3. DAC — Discretionary Access Control
In DAC, the owner of a resource generally determines which users or groups can access it, subject to system policy.


4. MAC — Mandatory Access Control
In MAC, access decisions are enforced according to a centrally defined security policy.
Ordinary resource owners cannot override this policy at their discretion.


* Bell-LaPadula → Protect secrets.  
* Biba → Protect trusted information.  

5. RBAC — Role-Based Access Control
In RBAC, access permissions are assigned to roles, and users are assigned appropriate roles.
Instead of assigning individual permissions to every employee, administrators define permissions at the role level.

6. ABAC — Attribute-Based Access Control
ABAC determines access using attributes associated with the subject, object, requested operation and environment.
Attribute type	Examples
Subject	Department, role, employee status
Object	Owner, sensitivity, classification
Action	Read, write, delete
Environment	Time, location, device trust


7. DAC vs. MAC vs. RBAC vs. ABAC
Must learn by heart
Feature	DAC	MAC	RBAC	ABAC
Based on	Ownership	Central policy	Roles	Attributes
Permission authority	Resource owner	Security policy	Role administrator	Policy rules
Flexibility	High	Restricted	High	Very high
Complexity	Low	Medium to high	Medium	High
Example	Unix file permissions	SELinux	Employee roles	Context-aware access
Typical usage	General-purpose OS	High-security systems	Organizations	Dynamic cloud systems


OS Security Threats and Countermeasures

1. Fundamental Security Terminology
Before understanding security threats, learn these five terms.
Term	Meaning
Asset	Resource that needs protection
Vulnerability	Weakness in a system
Threat	Potential cause of harm
Exploit	Method that takes advantage of a vulnerability
Risk	Potential loss considering likelihood and impact

2. Types of Malware

￼


3. Buffer Overflow
A buffer overflow occurs when a program writes more data into a buffer than its allocated capacity.


4. Operating System Memory Security Mechanisms
A. ASLR — Address Space Layout Randomization
ASLR randomizes the locations of selected memory regions, making their addresses less predictable.


B. DEP — Data Execution Prevention
DEP prevents instructions from being executed in memory regions that are not marked executable.


C. Stack Canaries
A stack canary is a protected value placed in a stack frame to help detect certain forms of stack corruption.
D. W^X — Write XOR Execute
W^X is a security policy that aims to prevent memory from being writable and executable simultaneously.
Writable	Executable	W^X policy
Yes	No	Allowed
No	Yes	Allowed
No	No	Allowed
Yes	Yes	Disallowed
Interview trap: ASLR, DEP and stack canaries are usually complementary mitigation techniques, not substitutes for fixing vulnerable code.
6. Denial-of-Service (DoS)
A denial-of-service attack attempts to make a system or service unavailable to legitimate users.
DoS vs. DDoS
DoS	DDoS
May originate from a single source	Uses multiple distributed sources
Exhausts resources or disrupts services	Distributed resource exhaustion or disruption
Violates availability	Violates availability


7. Race Conditions and TOCTOU
TOCTOU stands for Time of Check to Time of Use.
It describes a race condition in which the state of a resource changes between a security check and its subsequent use.



9. Firewall, IDS and IPS
Mechanism	Function
Firewall	Allows or blocks traffic according to policy
IDS	Intrusion Detection System — detects suspicious activity
IPS	Intrusion Prevention System — detects and attempts to block harmful activity
Antivirus	Detects and mitigates malware
EDR	Endpoint Detection and Response — monitors endpoint activity and supports response
Memory trick:
* Firewall → Filter.  
* IDS → Detect.  
* IPS → Detect and prevent.  



1. Linux File Permissions
Linux divides permissions into three categories:
* Owner (u): Owner of the file.  
* Group (g): Members of the associated group.  
* Others (o): Remaining users.  
-
File type
rwx
Owner
r-x
Group
r--
Others
2. Octal Permissions
Octal	Permission	Meaning
0	---	No access
1	--x	Execute
2	-w-	Write
3	-wx	Write + execute
4	r--	Read
5	r-x	Read + execute
6	rw-	Read + write
7	rwx	Full permission
Remember: Read = 4, Write = 2, Execute = 1.
Example:
\[ 754=(4+2+1)(4+1)(4) \]
rwxr-xr--
3. Important Linux Commands
Command	Purpose
ls -l	Display permissions
chmod 755 file	Change permissions
chmod u+x file	Add owner execute permission
chmod g-w file	Remove group write permission
chown rahul file	Change owner
chgrp developers file	Change group
umask	View current permission mask
4. File vs. Directory Permissions
Permission	File	Directory
Read	Read contents	List entry names
Write	Modify contents	Create or remove entries, normally with execute permission
Execute	Execute program	Traverse directory
Interview trap: Deleting a file primarily depends on permissions of its parent directory, not the file's own write permission. Sticky-bit restrictions may also apply.
5. Umask
Umask determines which permission bits are removed when creating new files or directories.
\[ \boxed{Final=Requested\ Permissions\ \&\ \sim umask} \]
Typical requested permissions:
* Files: 666  
* Directories: 777  
Umask	File permissions	Directory permissions
022	644	755
027	640	750
077	600	700
002	664	775
Exam trap: Umask uses bitwise operations, not ordinary subtraction. It does not grant permissions that were not requested.
6. Special Permissions
Permission	Value	Purpose
SUID	4	Executable may run with owner's effective UID
SGID	2	Executable may run with owning group's effective GID; directories support group inheritance
Sticky bit	1	Restricts deletion or renaming of directory entries
Command	Representation
chmod 4755 file	rwsr-xr-x
chmod 2755 file	rwxr-sr-x
chmod 1777 directory	rwxrwxrwt
Lowercase s or t indicates the corresponding execute bit is set; uppercase S or T indicates it is absent.
7. Interactive Permission Calculator
Owner
7 — rwx
Group
5 — r-x
Others
4 — r--
Octal permissions
754
Symbolic permissions
rwxr-xr--
chmod 754 file
8. Important Numerical Questions
Question	Answer
Convert rwxrw-r-- to octal	764
Convert 751 to symbolic	rwxr-x--x
File permission with umask 027	640
Directory permission with umask 077	700
Add SUID to 755	4755
Add sticky bit to 777	1777
Total combinations of nine standard permission bits	\(2^9=512\)
Including three special permission bits	\(2^{12}=4096\)
