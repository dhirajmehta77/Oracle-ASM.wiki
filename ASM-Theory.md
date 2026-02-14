# How to Rename ASM Diskgroup ??
_Rename : DATA to DGDATA_

## Check the cluster Services:
<img width="816" height="496" alt="image" src="https://github.com/user-attachments/assets/9ad9c484-95b9-4b19-8722-3b837dc33c4b" />

## Check for Diskgroup which are mounted:

<img width="1037" height="218" alt="image" src="https://github.com/user-attachments/assets/a10a34e3-8723-4903-ab7b-e2272f12d8bc" />

## Check Status of Diskgroup:

<img width="1314" height="97" alt="image" src="https://github.com/user-attachments/assets/9731d5b9-ef8c-4fb1-8f85-93f4cabf6c5b" />

## Disable Has/CRS Services:

<img width="895" height="78" alt="image" src="https://github.com/user-attachments/assets/e587db92-bd67-43e6-bb3d-b66721d11a97" />

## Unmount the Diskgroup which you want to rename it:

<img width="991" height="62" alt="image" src="https://github.com/user-attachments/assets/79e23e9c-267b-4e79-ae42-3d8d0fa2823d" />

*it'll will throw error so we use -f 
<img width="643" height="29" alt="image" src="https://github.com/user-attachments/assets/0db3fbb3-a8f6-44d0-afe6-9d87b9935d1f" />
* verify
<img width="1294" height="103" alt="image" src="https://github.com/user-attachments/assets/50b995c2-00e9-4cd0-9571-e42ea5ab733e" />

## Check for Diskgroup Status (Offline):

<img width="1065" height="213" alt="image" src="https://github.com/user-attachments/assets/89ca93bf-0b18-4c43-a9f4-db74ec67e606" />

## Rename the Diskgroup (From DATA to DGDATA):

<img width="1075" height="562" alt="image" src="https://github.com/user-attachments/assets/a73ae362-4467-4ba2-8ae6-e2c5ce3bf73c" />

## Once Rename is completed, mount the Diskgroup & Check the services (Online):

<img width="1099" height="281" alt="image" src="https://github.com/user-attachments/assets/f6fe7f62-d7be-438a-85fd-f1e55f8b89de" />

## Remove the old diskgroup:

<img width="976" height="107" alt="image" src="https://github.com/user-attachments/assets/deb35cba-8e5e-41b5-be6b-83ffcb1b1bd8" />
* we got an error while removing the old diskgroup 
* to FIX
<img width="810" height="345" alt="image" src="https://github.com/user-attachments/assets/494d5b7e-9625-46c4-ae66-3125e800a54f" />
<img width="1123" height="28" alt="image" src="https://github.com/user-attachments/assets/0767598b-3cd4-4983-ab49-ba58d6872967" />

* verify----
<img width="1097" height="344" alt="image" src="https://github.com/user-attachments/assets/9c5ebaf6-721b-4007-bef5-c41f82704904" />

* REMOVED 

<img width="764" height="27" alt="image" src="https://github.com/user-attachments/assets/52ab18a9-92db-42c8-bdb2-af62a6ec7cc4" />

* VERIFY

<img width="1070" height="219" alt="image" src="https://github.com/user-attachments/assets/04f37aaa-7f94-4a24-83e7-ae786c9daf70" />



# Background Processes in Oracle ASM
* Once the ASM instance is started, all the basic background processes, as well as some that are specific to the operation of ASM, are started.

_On Linux, the ASM processes can be listed using the following command:_

`ps -ef |grep asm`

<img width="704" height="424" alt="image" src="https://github.com/user-attachments/assets/e052d4c4-6579-436b-a72d-f9c3bf19454b" />

**Some of the more important ASM background processes:**

* ARBx These are the slave processes that do the rebalance activity (where x is a number).

* ASMB - This process is used to provide information to and from the Cluster Synchronization Service (CSS) used by ASM to manage the disk resources. It is also used to update statistics and provide a heartbeat mechanism.

* CKPT - The CKPT process manages cross-instance calls (in RAC).

* DBWR - This process manages the SGA buffer cache in the ASM instance. DBWR writes out dirty buffers (changed metadata buffers) from the ASM buffer cache to disk.

* GMON - This process is responsible for managing the disk-level activities (drop/offline) and advancing diskgroup compatibility.

* KATE - The Konductor or ASM Temporary Errands (KATE) process is used to process disks online. This process runs in the ASM instance and is started only when an offline disk is online.

* LGWR - The LGWR process maintains the ASM Active Change Directory (ACD) buffers from the ASM instance and flushes ACD change records to disk.

* MARK - The Mark Allocation Unit (AU) for Resync Koordinator (MARK) process coordinates the updates to the Staleness Registry when the disks go offline. This process runs in the RDBMS instance and is started only when disks go offline in ASM redundancy diskgroups.

* PING - The PING process measures network latency and has the same functionality in RDBMS instances.

* PMON - This manages processes and process death in the ASM instance.

* PSP0 - This process spawner process is responsible for creating and managing other Oracle processes.

* PZ9x - These processes are parallel slave processes (where x is a number), used in fetching data on behalf of GV$ queries.

* RBAL - This opens all device files as part of discovery and coordinates the rebalance activity.

* SMON - This process is the system monitor and also acts as a liaison to the Cluster Synchronization Services (CSS) process (in Oracle Clusterware) for node monitoring.

* VKTM - This process is used to maintain the fast timer and has the same functionality in the RDBMS instances.

# How to move/copy controlfile from filesystem to ASM ??

## step:-1. Create a pfile as a backup of your spfile
<img width="971" height="93" alt="image" src="https://github.com/user-attachments/assets/4a27f78c-b0b7-4948-ad16-e33b47f93313" />

## STEP:-2. Update the control_file parameter in the spfile.

<img width="893" height="244" alt="image" src="https://github.com/user-attachments/assets/1beb8cd6-fb06-40e1-85fd-b4bb08a7b75f" />












## 