# Memory Management:
* The capacity of memory has been increasing quickly, however not quite as fast as the size of programs.
* The operating system is responsible for utilizing the memory efficiently.
## Basic Memory Management:
* There are pieces of the operating system called **modules** which keep record of where memory is and allocating newly introduced pieces of memory.
- There are multiple ways to do this: Virtual Memory, Segmentation, and Partitioning.
### Partitioning:
* Breaking apart the space for memory into smaller pieces, called partitions.
- This helps the operating system deal with many tasks at once.
* There are two different types of partitions: Fixed and Variable
-  Fixed partitions are blocks which are of a pre-determined size, while variable partitions can have their size adjusted following their creation.
### Virtual Memory:
* A way to "trick" an application into thinking it has an address space, despite the physical characteristics of the actual storage method. It is useful for bigger apps and is more efficient. Note - the central processing unit also works with virtual memory, not just the operating system.
### Paging:
* Page frames, which are used to store equal size pieces of memory, and pages, which store equally sized programs, are used so that any page can fit inside any page frame because of their equal size.
* A downfall is that if there is not enough room in memory the entire program is not able to be stored in RAM (or physical memory).
* The operating system can troubleshoot this information to attempt to retrieve the additional program data.
## Memory Management Requirements:
### Relocation - Programs can be in a variety of areas, they do not need to be in a specific place.
### Protection - Processes need to ensure that there is no memory being written over by other processes, thus the memory is looked at upon running time.
### Sharing - Although protection is crucial, there also needs to be opportunity for a few processes to have access to the same memory area. This helps minimize duplicate programs, thus saving space and remaining more efficient.
### Contiguous Organization - Programs typically are arranged in an ordered fashion, containing data that has varying levels of modifiable content.
### Non-contiguous Organization - The memory is sorted based on the size requirements rather than an ordered fashion.
## Segmentation:
* A common way to ensure the security of memory is to break it apart and have segments undergo a process to validate them based on their length.
# Process Management:
## Introduction:
The central processing unit is used for user programs, but also system ones. When a program is being run, it is called a **process**.
* A process requires specific resources in order to be successful. They are provided at the time of creation. There is also data used for startup, called **input**
* The operating system has a set of responsibilities, including creating, removing, stopping resumption, and providing tools for lining up processes.
# The Concept of Process:
* A definition of the concept of process: "Unit of work individually schedulable by an operating system."
* A process is the "kinetic" version of a program, which would be considered "potential".
## Process Management:
* There are requirements the operating system has for processing. This includes upholding pieces of data effectively, and utilizing resources such as the central processing unit and memory, etc.
* It is important to note that more than one process can be used on the same processor, as long as there is a system in place to allocate time for each process.
* The operating system has to be able to perform multiple tasks in order to be successful. It needs to manage the movement and regulation of processes, along with organizing them.
## Process States:
* There are five different states which a process may be in:
### Executing
* In control of a central processing unit.
### Waiting
* Capable of running, but not in control of a central processing unit.
### Blocked
* Still needs some amount of input or output to be processed before proceeding.
### Suspended
* Is capable of running, but does not have a scheduled slot for the process.
### Ready
* Located in memory and capable of execution when needed.
## Implementation of Processes:
* There is a "process table" or "process control block (PCB)" or "switch frame" which compiles the information regarding the processes so that it remains up to date when called upon for usage again.
* There are many things which are stored in a PCB, but a few memorable ones are scheduling information and memory management information.
## Threads: 
* Considered parts of a program which are separately scheduled so that they are not dependent on one another.
### Why Use Threads?
* Resource sharing is better assuming the schedule has an idea of what is going to happen beforehand. It utilizes the central processing unit fully by always executing some part of the program.
* It is a more efficient use of the CPU to use threads and saves time because less external things are involved (ex. kernel).
# Process Scheduling:
* Goal is to make best possible use of the CPU and accomplish more work in less time. (A.K.A. Throughput)
## Scheduling Objectives: 
### Maximize throughput.
* The goal is again to do as much as possible in a short amount of time.
### Predictability.
* It is beneficial to attempt to maintain consistency in the processing time and demand of a task regardless of the system strain.
### Minimize overhead.
* In other words, be efficient and try to avoid excess or waste of resources.
### Balance usage of resources.
* Prioritize less used resources when selecting, and keep the system **working**.
### Keep resources readily available.
* This will create faster turnover
### Do not put-off forever any process.
### Focus on priorities.
### Ensure access to important resources by running processes which are in possession early on.
### Even with high demand the scheduling tool should sacrifice quality slightly as opposed to complete failure.
# Memory Overview:
* Two main types: Random Access Memory (RAM), and Read Only Memory (ROM)
## RAM:
* There are both dynamic and static versions of RAM.
* SRAM is essentially cache memory, so it is located near the CPU, and DRAM is on the motherboard.
# Planning a Memory Installation:
## Memory Module Types:
* DRAM speeds have increased without ridiculous cost increases.
* The main types are considered synchronous and double data rate (DDR) modules.
* SDRAM is synchronized with the CPU for faster speeds
* DDR RAM utilizes both ends of the clock signal to send two times the data.
*The customizability and expandability is determined by the chipset.
# Memory Features:
* What can be used in the memory chips as an addition.
* Ex. Parity vs. Non-parity: Parity does error checks while non-parity does not.
* Memory modules can sometimes use more than one memory feature.
# Windows Disk Caching:
