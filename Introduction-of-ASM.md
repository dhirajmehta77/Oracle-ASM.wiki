# Defination

Oracle ASM is a volume manager and a file system for oracle database files that supports
* single instance oracle database
* oracle RAC configuration

**ASM Provides**
* Automatic striping 
* Automatic mirroring
* Automatic rebalancing

# Why ASM is Required

**Before ASM**
* DBA had to manage disks manually.
* OS file system was used.
* No automatic load balancing.
* Complex RAID configuration required.

**With ASM**
* Automatic striping
* Automatic mirroring
* Easy disk management
* High performance
* Reduced DBA effort

# ASM Architecture ----
<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/70991eb5-13c6-40e9-978c-006a0ce19bcd" />

## Architecture Components Explanation

1. ASM Instance
* A separate instance (not a database).
* It manages storage only.

* Contains:
  * Small SGA
  * Background processes such as:
    * RBAL (Rebalance Master)
    * ARBn (Rebalance Worker)
    * GMON (Group Monitor)

2. Disk Groups
* Logical collection of physical disks.

Examples:
* `DATA` → Stores database datafiles
* `FRA` → Flash Recovery Area
* `OCR/VOTE` → Cluster files (used in RAC)
> Database files are stored inside disk groups.

# Main Functions of ASM

1. Disk Group Management
* Creates and manages disk groups.
* Logical grouping of physical disks.

`CREATE DISKGROUP DATA NORMAL REDUNDANCY;`

2. Automatic Striping
* Distributes data across multiple disks.
* Improves performance.
* Reduces I/O bottlenecks.

3. Automatic Mirroring
* Creates multiple copies of data.
* Protects against disk failure.

Redundancy Types:
* External (no copies)
* Normal (2 copies)
* High (3 copies)

4. Automatic Rebalancing
When:
* Disk added
* Disk dropped
* Disk failure
ASM automatically redistributes data online.

# How ASM Makes DBA’s Work Easier

1. No Manual File System Management

DBA does NOT need to:
* Create mount points
* Manage file paths
* Configure RAID manually

2. No Need to Track Physical File Location

Instead of:
`/u01/oradata/prod/system01.dbf`
* ASM automatically handles:

`+DATA/PROD/DATAFILE/system.256.xxxxxx`
* DBA doesn’t worry about exact location.

3. Easy Disk Addition & Removal

Without ASM:
* Downtime required
* Manual data movement

With ASM:
`ALTER DISKGROUP DATA ADD DISK;`
* Online
* Automatic rebalance


4. Reduced Risk of Human Error

* No manual striping
* No manual mirroring
* No incorrect disk usage

7. RAC Storage Made Simple

* In clustered environments:
* Shared storage is mandatory.
* ASM provides centralized disk management.
* Multiple instances access same storage safely.

# Core ASM Background Processes

1. RBAL (Rebalance Master)
* Main coordinator of rebalance operations.
* Starts ARBn processes.
* Manages disk add/drop operations.

2. ARBn (Actual Rebalance Worker)
* Performs actual rebalance work.
* Moves extents from one disk to another.

Runs when:
* Disk is added
* Disk is dropped
* Rebalance command is issued
ARB0, ARB1, ARB2, etc. (multiple workers possible)
 
3. GMON (Group Monitor)
* Monitors disk groups.
* Detects disk failures.
* Updates disk group metadata.
* Triggers rebalance if needed.
Ensures disk group health.

4. MARK (Mark Allocation Unit for Recovery)
* Marks allocation units as stale.
* Used during disk failure handling.
* Helps in recovery operations.

5. ASMB 
* Maintains communication between the Database Instance and Oracle ASM instance


#  ASM Striping

Striping means distributing data across multiple disks.

ASM uses:
* Coarse striping (1 MB) → Datafiles
* Fine striping (128 KB) → Redo logs
  * Improves I/O performance
  * Balances load automatically

# ASM Allocation Units (AU)

* Smallest storage unit in ASM.
* Default size = 1 MB (can be 4MB, 8MB, etc.)
* All files are divided into Allocation Units.

# Oracle ASM Instance vs Database Instance
<pre>
=====================================================================
|        DATABASE INSTANCE        |          ASM INSTANCE            |
=====================================================================
| Purpose:                        | Purpose:                         |
| - Stores & processes data       | - Manages storage only           |
| - Runs SQL queries              | - No SQL processing              |
---------------------------------------------------------------------
| Memory:                         | Memory:                          |
| - Large SGA                     | - Small SGA                      |
|   (Buffer Cache, Shared Pool)   |   (Metadata Cache)               |
---------------------------------------------------------------------
| Background Processes:           | Background Processes:            |
| - DBWn                          | - RBAL                           |
| - LGWR                          | - ARBn                           |
| - CKPT                          | - GMON                           |
| - SMON                          | - MARK                           |
| - PMON                          |                                  |
---------------------------------------------------------------------
| Data Files:                     | Disk Groups:                     |
| - Datafiles                     | - DATA                           |
| - Control files                 | - FRA                            |
| - Redo logs                     | - OCR/VOTE (RAC)                 |
---------------------------------------------------------------------
| I/O Handling:                   | I/O Handling:                    |
| - Performs actual read/write    | - Provides extent mapping        |
| - DBWR writes data              | - Controls striping/mirroring    |
=====================================================================
</pre>














