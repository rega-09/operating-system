DAY -9


File System Fundamentals


1. What is a File?
A file is a named collection of related information stored on storage devices.
It provides an abstraction that allows users and applications to access persistent data without worrying about its physical storage location.


2. What is a File System?
It is a mechanism used by os to basically carry out the CRUD operations .

￼



3. File Attributes (Metadata)
Metadata is information describing a file rather than its actual contents.
Attribute	Description
Name	Human-readable identifier
Identifier	Unique internal file identifier
Type	Nature of the file
Location	References to storage blocks
Size	Current file length
Protection	Access permissions
Owner	File owner
Timestamps	Creation, modification or access information


6. Disk Blocks
Storage space is commonly managed in fixed-size units called blocks.
A file occupies one or more blocks depending on its size.
￼


File Access Methods
There are three major file access methods:
1. Sequential access:records are accessed one after another in a predefined order.  
2. Direct access:allows a program to access a particular location in a file without traversing all previous records.  
3. Indexed access:Indexed access uses an auxiliary index that maps keys or record identifiers to locations within a file.
* Instead of searching the entire file, the application searches the index first.
  


￼

￼

￼

￼



￼


Linked Allocation and FAT

1. What is Linked Allocation?
Is a file allocation method in which a file is stored as a linked list of disk blocks that need not occupy consecutive locations.

￼




2. Advantages and Disadvantages
Advantages	Disadvantages
No requirement for contiguous blocks	Pointer storage overhead
No external fragmentation at block-allocation level	Inefficient random access
Files can grow dynamically	Pointer corruption can damage the chain
Simple allocation and deallocation	Scattered blocks may reduce HDD performance
￼


￼

Indexed Allocation
￼


Inodes and Multilevel Indexing

1. What is an Inode?
Stands for index node.
An inode is a data structure used in unix like file system to store file metadata and information about the location of file data.
What does an inode contain?
* File size.  
* File type.  
* Access permissions.  
* Owner and group identifiers.  
* Timestamps.  
* Hard link count.  
* Data block pointers or other block mapping information.  
2. Structure of a Classical Unix-Style Inode
Pointer type	Quantity
Direct pointers	12
Single-indirect pointer	1
Double-indirect pointer	1
Triple-indirect pointer	1
Total	15


￼


3. Types of Inode Pointers
Direct pointer
Points directly to a data block.
\[ \text{Inode}\rightarrow\text{Data} \]
Single-indirect pointer
Points to an index block containing data-block addresses.
\[ \text{Inode}\rightarrow\text{Index}\rightarrow\text{Data} \]
Double-indirect pointer
Passes through two levels of index blocks before reaching data.
Triple-indirect pointer
Passes through three levels of index blocks before reaching data.
      $
￼
k^3 is the triple indirect
