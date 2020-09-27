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
## Virtual Memory
* Again, virtual memory is utilizing space in the hard drive in a way that would typically be used as RAM.
* There are benefits to virtual memory, especially when it comes to managing big applications and multitasking.
* The amount of memory used on the hard drive is capable of changing depending on the requirements of the system.
## Paging file:
* Is that space in the hard drive used as RAM.
* In the windows operating system it is beneficial to have lots of space in the hard drive for virtual memory.
* If looking at 32-bit windows, the virtual memory has 4GB of space for an address with half being shared with the system, and half for a specific application.
* The size of the memory is a block of 4KB, which is the size of a page.
* The operating system will always want to use RAM for an application, as it is faster than hard drive access. Pages themselves can be "swapped" in and out of a nonpermanent file.
* Applications have their own individual memory space, so that they may be access reliably via an address. 
* The process for Windows in 64-bit is slightly different in its allocation of storage, but the overall concept is roughly similar.
# Monitoring Memory Usage in Windows
* There are options in the Windows task manager which display the memory usage and CPU usage.
* Each field has a purpose, and a corresponding description:
### Total Physical Memory
* How much RAM is on the computer.
### Cached Physical Memory
* What pages are capable of being written onto disk and become accessible.
### Available Physical Memory
* Both of the above combined for application usage.
### Free Physical Memory
* How much physical RAM is available.
### Paged Kernel Memory
* Memory useable by applications which can be copied to a paging file to allow for more RAM space.
### Nonpaged Kernel Memory
* Memory which is only useable by the OS and stays within RAM.
### Handles
* How many resources being handled by the OS
### Threads
* How many objects are inside processes which are running, and executing instructions.
### Processes
* A program which is actively being run.
### Up Time
* A clock recording the length of time a system has been running.
### Commit (GB)
* An image of the number of requests for virtual memory.
* This can be used to determine if more RAM is needed, by looking at if the commit data is greater than the total physical memory.
## Redesigned Task Manager
* The newer task managers have different labels for finding information, however the data itself represents the same things.
* The newer task manager has labels called:
### In Use
* How much memory is being used at the moment.
### Modified
* Data held by memory which must be moved onto the drive before that location in the memory may be used alternatively.
### Standby
* How much cached memory there is which is not being used.
### Free
* How much memory is able to be used still.
### Available
* How much physical memory is available for application and/or OS use.
### Committed
* Two numerical values: Amount of memory that is needed, and the amount of memory available.
### Cached
* Memory space which should be written onto disk so it may become available, and currently unused cached data.
### Paged Pool
* Memory specific to OS function and drivers that is capable of being written onto disk.
### Non-Paged Pool
* Memory used for the same purposes as above, but is not capable of being written onto disk.
### Speed
* How fast the RAM chips are.
### Slots Used
* The total number of memory slots and the amount that are being used for modules.
### Form Factor
* What kind of module is used in a computer, ex. DIMM.
### Hardware Reserved
* Memory with the specific purpose of drivers and firmware, in other words it cannot be used for any other purpose.
# Flash Memory
* Is a solid state form of memory, meaning it upholds data even without power.
* Seen as an alternative to BIOS chips.
* Commonly used to store the Operating System.
* Solid State Drives are an example of something which uses flash memory.
* It needs to be neither refreshed or have a consistent power supply.
## USB Drives
* Currently have a maximum storage of 256GB, however greater capacity is expected.
* After connection the flash drives are given a letter drive on the device.

***

# Questions to Consider:
## Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision?
I believe that flash memory is very convenient, however because of the current storage size restrictions, they can only hold so much. I think that once the storage capacity improves, flash memory will be superior in the long run because of its speed and convenience. I have used USB drives to store file information, and they provide quick access to information, and make it easy to transfer data from a computer to another machine, especially if the other machine does not have modern tools such as Bluetooth or nearby sharing for data transfer, and the other ports are outdated. USB-A ports are common, and thus have a more universal appeal to consumers as well.
## Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?
Before I had my own computer my family shared a laptop for various purposes, from work to entertainment. I really enjoyed playing videogames, however the computer itself did not have the best memory and this made the game and other processes run very slowly. It was not feasible to continue playing games on the computer because the framerate was so poor it was not enjoyable. Ultimately I solved the problem by having myself and the family invest in a new communal computer, as the one we were using was very outdated and was becoming less useful for even everyday tasks. Now that we have a newer computer, there are more options available to improve storage capacity and not overwhelm the memory. Because the issue became exceedingly worse on the old computer the problem was obviously the amount of memory the game was taking up, and all of the other applications and cache storage on the device. Even after clearing some caches and uninstalling unused applications, the issue persisted.