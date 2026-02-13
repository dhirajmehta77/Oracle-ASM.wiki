# FRA Utilization concept

_FRA = Fast Recovery Area_
* In Oracle Database, the Fast Recovery Area (FRA) is a centralized storage location where all recovery-related files are kept.
* It simplifies backup and recovery management.

## What files are stored in FRA

The FRA typically contains:
* Archived Redo Logs
* RMAN Backup Pieces
* Control File Autobackups
* Flashback Logs
* Foreign Archived Logs (in Data Guard environments)

## How to check FRA location 

`show parameter db_recovery_file_dest;`

<img width="821" height="150" alt="image" src="https://github.com/user-attachments/assets/4394f9d3-8532-48e2-863a-a7369cacdb05" />

## What is FRA Utilization

FRA Utilization means:

> How much of the allocated FRA space is currently being used.

Example:
* FRA size = 100 GB
* Used space = 65 GB

FRA utilization = 65%

## How to Set FRA Size

`ALTER SYSTEM SET db_recovery_file_dest_size=100G;`

`ALTER SYSTEM SET db_recovery_file_dest='/u01/app/oracle/FRA';`

## How to Check FRA Utilization
<pre>
SELECT NAME,
  ROUND(SPACE_LIMIT / 1024 / 1024 ) SPACE_LIMIT_MB,
   ROUND(SPACE_USED / 1024 /1024 ) SPACE_USED_MB,
  ROUND(SPACE_LIMIT / 1024 / 1024 ) - ROUND(SPACE_USED / 1024 /1024 ) SPACE_USABLE_MB,
  CEIL(((SPACE_USED / 1024) * 100) / (SPACE_LIMIT / 1024)) PRC_USED    FROM V$RECOVERY_FILE_DEST;`
</pre>

<img width="1309" height="146" alt="image" src="https://github.com/user-attachments/assets/b4d7d12d-a044-4b86-b8b1-d7d126590465" />

<pre>
SQL> select SPACE_USED/1024/1024
  2  "SPACE_USED(MB)" ,SPACE_LIMIT/1024/1024
  3  "SPACE_LIMIT(MB)" from  v$recovery_file_dest;

SPACE_USED(MB) SPACE_LIMIT(MB)
-------------- ---------------
           633            8900
</pre>

<img width="1309" height="157" alt="image" src="https://github.com/user-attachments/assets/578d8961-2035-47f8-bdf9-b3cbc75f78f8" />

<pre>
SQL>
col name for a44
col size_m for 999,999,999
col used_m for 999,999,999
col pct_used for 999
SELECT name
,       ceil( space_limit / 1024 / 1024) SIZE_MB
,       ceil( space_used  / 1024 / 1024) USED_MB
,       decode( nvl( space_used, 0),
        0, 0
        , ceil ( ( space_used / space_limit) * 100) ) PCT_USED
  7  FROM v$recovery_file_dest;

NAME                                            SIZE_MB    USED_MB PCT_USED
-------------------------------------------- ---------- ---------- --------
+FRA1                                              8900        633        8

SQL>
</pre>

<img width="1270" height="328" alt="image" src="https://github.com/user-attachments/assets/87c7f985-4a67-408a-a354-aae34eb46049" />

























