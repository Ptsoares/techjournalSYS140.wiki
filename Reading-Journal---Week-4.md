# Storage Methods
## Contiguous Allocation
* The size of the file is fixed and placed into a block of a specific length.
* It cannot become any larger than this initial size.
* It is organized through a table which provides the length and where the file begins in memory.
## Linked-List Allocation
* Files are put into blocks which do not need to be next to each other, and they are linked through a "pointer" to the next storage block.
* These files are capable of growing, however can become difficult to access due to their non-contiguous nature.
* They are organized through a table which has entries and corresponding information to access the next block used in storage.
* This system is susceptible to loss of data, because without the "pointer" or direction, the file is lost, and each segment is completely dependent on the previous.
## Segment Based Allocation
* Essentially a combination of the previous two methods of storage, having contiguous segments which are intended to shorten how long the computer spends looking for the storage area while still having expansion capabilities.
* Also very susceptible to fragmentation, or having many small pieces which would ultimately slow down the search time and take up lots of space.
## Indexed Allocation
* Again there is an initial max storage size stated at the time of creation, and there is a file which has the location of the other data blocks.
* The system is fast, however data can end up all over the place and it will take time to scour the hard drive.
## Multilevel Indexed Allocation
* Storage is layered in indexes, and the last three of 15 indexes have many pointers (over 1000).
* This system is good for both smaller and larger files, as small things are easily found in the earlier pointers, while the much larger ones can be grown inside of the later pointers.
* The access to bigger files is tedious however, and can slow things down.
## Inverted Allocation
* This system allows for files to share disk space as long as the content that is shared is the same, and saves space.
*  This is very useful when making small adjustments to a large file because when it tries to save the updated version, instead of just allocating more storage to a repeat of the earlier version, is shares the space with the exception of the new data.
# Secondary Storage Methods
## Introduction
* Main memory is how programs are run, but files cannot stay there because the data would not be saved when power is lost. 
* Secondary storage is how files can be stored with less fear of losing data and is capable of storing far larger amounts than main memory.
## Disk Structure
* Disks are the main way secondary storage is used. 
* Disks are made up of platters (which are double sided), and each platter has tracks on them.
* Tracks are divided into sectors.
* Cylinders are a group of tracks which have the same position on each and every disk.
* Disks vary in size and quantity.
* Like an address, in order to find the sector on the disk, the data which identifies it is required.
## Disk Performance Parameters
* The performance of storage hardware is measured in access time and disk bandwidth.
* Disk bandwidth is the movement of bytes over the the amount of time it takes to move the said bytes.
* When mechanical processes are used to access storage, there is a seek time and latency time, which involve the movement of the disks to find the correct track and sector, respectively.
## Calculating Access Time
### Seek Time
* How long it takes to move the read/write piece to the proper track
* Usually between 5-10ms
### Latency Time
* How long it takes for the disk to spin and access the proper sector.
* The type of disk affects the time it takes, whether it be a hard disk or floppy disk.
### Transfer Time
* How long it takes to move data from the secondary storage and main memory.
## Disk Space Management
* Disks have blocks which are of a specific size, file systems provide space for each block.
* This process results in some fragmentation.
* Larger blocks lead to more fragmentation
* Smaller blocks are more tedious and take longer to process.
* It is crucial to have proper use of space and the fastest possible access times for files.
## Free Space List
* When files are deleted it opens up the blocks which the data was occupying.
* There are multiple ways to use the free space list:
### Bit map or Bit vector
* By using 1's and 0's for occupied and open spaces, the open spaces are easy to find.
* The drawback is that the bitmaps take up quite a bit of space, and the process is not the most concise.
### Linked List
* Use of pointers to direct data to the next open block for storage until the last, which states "NULL"
### Free Sequence List
* Under the assumption that free blocks are often contiguous, a pointer can simply point to the first block in a set as opposed to all of the blocks.
* Is very concise, but still leads to fragmentation.
## Disk Scheduling
* Disks have many input/output requests, and by creating an order the system is streamlined.
* Some examples include: First come first serve, shortest seek time, and certain scanning methods.
* One of those methods is SCAN scheduling, which moves from one side of the disk to the other, and then reverses the process.
# Storage Devices Overview
* There are multiple examples of storage devices, which include optical, flash, and magnetic media.
* Data can be stored in the cloud, which is essentially a number of remote servers and drivers.
## Hard Drive Overview
* Store larger amounts of data than a flash drive, and are faster.
* There are different sizes of hard drives, each being used for different devices or purposes.
## Solid State Drive (SSD) Overview
* Use DRAM or nonvolatile flash memory, as opposed to mechanical ones like in hard drives.
* It is because of this that most hard drive failures are avoided, because there aren't any dynamic parts which can break or damage other parts.
* SSD are a more reliable alternative to hard drives and can even be used with hard drives.
* There is better performance on an SSD compared to a hard drive.
* **Write amplification** is how much space is affected by writing new memory.
* SSD's take more time to write than to read.
* **Wear leveling** is erasing and writing data with every block of memory as opposed to repeated use of certain blocks.
* NAND is what an SSD uses for showing if data is in a block or not. The NAND flash memory does not require power to store the data.
* The disadvantage to SSD's is that they cost a lot more than hard drives.
* There are options which combine the technology of SSD's and hard drives, which sorts data based on how frequently the data would be accessed.
* These are called SSHDs and are more cost effective and reliable then either getting a SSD or hard drive.
## Hard Drive Interfaces Overview
* Operation of the hard drive is dependent on rules.
* The rules make up an interface.
* Two types of interfaces are Integrated Drive Electronics (IDE) and Small Computer System Interface (SCSI)
* IDE is the primary interface for home/office computers.
* Both interfaces send many bits through multiple pathways, and need to wait for bus access.
* Serial devices are used now for both interfaces, and are used in conjunction with network attached storage and storage area networks.
* Serial design is two devices which share one connection and bits are sent through the link individually.
## Hard Drive Preparation Overview - Cluster, Sector, and Cylinder
* By segmenting the hard drive the operating system is remaining more efficient and can use a cluster for files.
* Clusters must have at least the minimum space for a file.
* Clusters are made up of multiple sectors
* When a hard drive is partitioned in an effective manner, less space on the hard drive is wasted.
* Clusters have default sizes, and the cluster size depends on the number of sectors and the partition size itself. For example, a partition size of 16TB or less will have 8 sectors and a cluster size of 4kB.
* Cylinders are again the sectors which line up with one another on platters down a column.
* Partitions which are not the primary partition are considered extended partitions, and make up the cylinders that are not in the primary partition.
* Extended partitions allow drives to be broken down into logical drives, which is given a letter and can only have one extended partition for each drive.
## Fault Tolerance
* Drive arrays are two plus hard drives which are intended for writing redundant data with the goal of better performance and protecting data should one of the hard drives experience failure.
* There are both hardware and software options for RAID, which stands for Redundant array of independent disks.
* Fault tolerance is defined as being able to continue after failure of either hardware or software.
* RAID comes in different levels, ranging from 0-5.
* Level 0 doesn't provide any fault tolerance but has good performance, while level 1 minimizes the risk of hard drive failure. 0+1 is exactly as it sounds, a combination of levels 0 and 1, and requires a minimum of 4 hard drives in order to operate. 0+1 has a fast read time, but isn't quite as fast when writing. 1+0 is similar to 0+1, and level 5 writes to 3+ hard drives, and is very safe because of the data recovery process and can both read and write data in a quick manner.

***

# Guiding Questions:
* Have you encountered RAID in the past? Based on the resilience/performance tradeoffs, which level of RAID do you prefer?
I have not, at least as far as I know. After reading about the different types, level 5 seems to be the best option as it has both security and performance, so that not many sacrifices need to be made when determining what to prioritize.
* Based on the storage management handout, do you think contiguous, chained, or indexed allocation is the best method for allocating hard drive space?
I believe that indexed allocation is the best method for allocating hard drive space, as it has fast access and is capable of increasing the file size.