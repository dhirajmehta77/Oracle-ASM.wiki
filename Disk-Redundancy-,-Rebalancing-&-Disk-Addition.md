# Disk Redundancy

Disk redundancy means 
* how many copies of data ASM keeps to protect the database from disk failure.

If a disk crashes, will your database still run?
* Redundancy decides the answer.

## Why Redundancy is Needed?

* Hard disks can fail anytime.
* If database files exist on only one disk → data loss + database down
  * ASM solves this by:
     * Mirroring data
      * Keeping extra copies
       * Automatically reading from surviving disks

## Types of ASM Disk Redundancy
<pre>
+------------+------------------+---------------------------+------------------+
| Redundancy | Copies of Data   | Fault Tolerance           | Storage Usage    |
+------------+------------------+---------------------------+------------------+
| EXTERNAL   | 1 Copy           | Depends on storage layer  | 100% Usable      |
| NORMAL     | 2 Copies         | Survive 1 disk failure    | 50% Usable       |
| HIGH       | 3 Copies         | Survive 2 disk failures   | 33% Usable       |
+------------+------------------+---------------------------+------------------+
</pre>

### 1. External Redundancy

**Concept**
* ASM does no mirroring
* Storage/Hardware (SAN/RAID) handles protection.

`CREATE DISKGROUP DATA EXTERNAL REDUNDANCY;`

### 2. Normal Redundancy (Most Common)

**Concept**
ASM keeps 2 copies of every data extent

`CREATE DISKGROUP DATA NORMAL REDUNDANCY;`

**How it Works**

 Disk Group: 4 disks
 * Disk1 --- Original
 * Disk2 --- Mirror
 * Disk3 --- Original
 * Disk4 --- Mirror

If one disk fails → database continues normally

* Storage Usage
  * 50% usable space

Example:
* 10 TB disks → usable only 5 TB

**Advantage**

Best balance between:
* Safety
* Storage
* Performance

### 3. High Redundancy

**Concept**

ASM keeps 3 copies of data

`CREATE DISKGROUP DATA HIGH REDUNDANCY;`

**Fault Tolerance**
* Database survives 2 disk failures

**Storage Usage**
* Only 33% usable

Example:
* 9 TB disks → usable 3 TB

**When Used**
* Banking systems
* Critical production
* 24×7 applications

> Disk redundancy in ASM determines how many copies of data are stored to protect the database from disk failures, providing high availability through automatic mirroring and rebalancing.





