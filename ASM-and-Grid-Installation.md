# _Oracle 19c Installation on Linux with ASM in Standalone database_

> **Installation oracle Linux 7.9 (OLE7.9.iso)**
>>  Steps.....

1. Prerequisites 
2. Configure Oracle ASM 
3. Install Grid Software
4. Configure ASM Diskgroups 
5. Install Oracle Software 
6. DBCA Create Database on ASM

# Step:-1 ---- Prerequisites

* We must log in as a root user
##  install these packages

* <img width="740" height="30" alt="image" src="https://github.com/user-attachments/assets/12ef65a5-4652-4c8b-af17-168e20d17c55" />
* <img width="514" height="30" alt="image" src="https://github.com/user-attachments/assets/d6d55441-f7e8-4bb4-9eba-6111e9234815" />
* <img width="589" height="28" alt="image" src="https://github.com/user-attachments/assets/6b7355b3-c65e-4597-ac12-de423f2aeb97" />


##  Add below OS groups

<img width="540" height="70" alt="image" src="https://github.com/user-attachments/assets/e303a7ab-d40a-4dab-ae62-be6a8425d40c" />

##  Add  asmdba as secondary group to Oracle user

<img width="533" height="29" alt="image" src="https://github.com/user-attachments/assets/d967dc73-8708-4a13-8cbe-d6b25731191d" />

## Create Grid User
<img width="1021" height="25" alt="image" src="https://github.com/user-attachments/assets/3bd4c098-d7ef-4ddc-ac77-46969edbc42b" />

## Change the password for Oracle and Grid user
<img width="671" height="161" alt="image" src="https://github.com/user-attachments/assets/c153c410-3b48-4588-8d07-1aadee4a936e" />
<img width="635" height="151" alt="image" src="https://github.com/user-attachments/assets/ab93b876-a789-4241-b929-914843df10dc" />

## Create the Directories for Oracle Database installation
<img width="777" height="70" alt="image" src="https://github.com/user-attachments/assets/509721dd-697f-4729-8477-78c69150f148" />

## Create the Directories for Oracle Grid installation
<img width="757" height="93" alt="image" src="https://github.com/user-attachments/assets/b49aedbb-1ed5-41b3-b905-6ac89cdf1f92" />

# Step:-2 ----- Configure Oracle ASM
<img width="800" height="313" alt="image" src="https://github.com/user-attachments/assets/a1cbb4dc-2424-4b64-a152-28f0f3816183" />

## Load / initiate Oracle ASM
<img width="674" height="113" alt="image" src="https://github.com/user-attachments/assets/9f2f6a92-6ef3-453f-8a94-fba5ec3f57fb" />

* Creating /dev/oracleasm mount point: /dev/oracleasm
Loading module “oracleasm”: oracleasm
Configuring “Oracleasm” to use device physical block size
Mounting ASMlib driver filesystem: /dev/oracleasm

## Now we have to shut down the DB for adding the HDD
<img width="299" height="24" alt="image" src="https://github.com/user-attachments/assets/8611a858-e974-4563-9cab-acb571b7848b" />

* Add 30GB  Harddisk
* Add 30 GB HDD to virtual machine which we will use to create 2 partitions of 15 GB each for our ASM disks.
* Open Virtual machine >> Settings >> Storage >> Controller: SATA >> Create new disk

* <img width="774" height="480" alt="image" src="https://github.com/user-attachments/assets/77807364-6745-4fda-afd4-46535ae07b62" />
* <img width="491" height="412" alt="image" src="https://github.com/user-attachments/assets/a7f00cfd-0eda-441d-93bb-d9ad0ca463e3" />
* <img width="524" height="368" alt="image" src="https://github.com/user-attachments/assets/5bf22a3a-666d-4341-9f6d-f7f35260a999" />
* <img width="718" height="489" alt="image" src="https://github.com/user-attachments/assets/dc634126-62c5-4238-8f8a-2545151ae8e5" />
* <img width="772" height="482" alt="image" src="https://github.com/user-attachments/assets/dd05b760-6f64-4e0e-80a8-32f1ec96faed" />
* <img width="536" height="117" alt="image" src="https://github.com/user-attachments/assets/640354ed-e853-4b5c-8c86-7e9c65d8e636" />

## Start virtual machine and login as root user to format the newly added disk

<img width="737" height="587" alt="image" src="https://github.com/user-attachments/assets/1c2a1063-8412-4f44-b25c-1a75fd622a5e" />

* **/dev/sdb is not yet formatted. Let's create 2 partitions on sdb**
<img width="778" height="589" alt="image" src="https://github.com/user-attachments/assets/6a8f3138-f2a8-46e7-a116-c37499b7265a" />

# Step:-3 ------- Create separate ASM Disk for each partition

<img width="609" height="194" alt="image" src="https://github.com/user-attachments/assets/c6cd030c-7200-4c7c-8a86-d29b398e7199" />

* Now verify ASN disks

<img width="593" height="134" alt="image" src="https://github.com/user-attachments/assets/28f977df-13ed-49b9-ad80-06e6ce7f3446" />

# Step:-4 ------ Install Grid Software

##  Edit Grid user Bash_Profile but take .bash_profile backup before editing it
>  From Grid user-----
<img width="605" height="80" alt="image" src="https://github.com/user-attachments/assets/335d0b6d-0869-4c5b-98bd-843bd3ddf7bb" />
<img width="661" height="651" alt="image" src="https://github.com/user-attachments/assets/12988e90-1387-47e9-bf70-6db979949ef6" />

## Execute the bash profile and check the environment variables
<img width="551" height="120" alt="image" src="https://github.com/user-attachments/assets/afa9b400-60ae-4436-b264-c96149c89dc0" />

## Now from ROOT user Unzip 19c grid software under grid home 
<img width="1174" height="370" alt="image" src="https://github.com/user-attachments/assets/50c67c99-7563-4673-a4d2-e578c45af118" />

## Restart your server to overcome graphics issues. (init 6 or shutdown -r now)
> From Grid User----

<img width="638" height="25" alt="image" src="https://github.com/user-attachments/assets/cedae385-fe56-40a0-ba00-4a1e44c9cc9e" />
<img width="628" height="24" alt="image" src="https://github.com/user-attachments/assets/95ab4d42-d90a-4a5d-a179-cfc31d0655e1" />
<img width="448" height="26" alt="image" src="https://github.com/user-attachments/assets/6e2108e9-d93b-4f88-bdb3-3ffb354b89ee" />
<img width="805" height="635" alt="image" src="https://github.com/user-attachments/assets/8672e7ab-b618-41ef-b0b0-ed552dd57d63" />
<img width="804" height="631" alt="image" src="https://github.com/user-attachments/assets/f4140a5b-39a4-428f-b380-431b0f8d64a8" />
<img width="803" height="636" alt="image" src="https://github.com/user-attachments/assets/059dd992-39e1-44a8-8136-63464aba0ebf" />
<img width="805" height="636" alt="image" src="https://github.com/user-attachments/assets/36c4a208-5a18-49e7-9122-98cd5f989b5f" />
<img width="803" height="636" alt="image" src="https://github.com/user-attachments/assets/94834d2c-ad85-4dd5-ab36-fb63459b7649" />
<img width="803" height="632" alt="image" src="https://github.com/user-attachments/assets/c1d44d09-fcec-4a8d-8240-699cfb55ce1b" />
<img width="803" height="631" alt="image" src="https://github.com/user-attachments/assets/ff49fbf9-d9fd-4335-993f-21873b299d67" />
<img width="798" height="627" alt="image" src="https://github.com/user-attachments/assets/531e7f41-2258-4b61-b747-b7bcbdae5886" />
<img width="800" height="633" alt="image" src="https://github.com/user-attachments/assets/f606ddad-30ee-403e-9c2c-b9a65cff1f27" />
<img width="799" height="631" alt="image" src="https://github.com/user-attachments/assets/d7f7b734-9058-481b-a9f2-80e887acc221" />

> Run the script from ROOT user 

<img width="1002" height="38" alt="image" src="https://github.com/user-attachments/assets/3ee59f5c-8ceb-47af-b03b-94df94297d16" />
<img width="799" height="625" alt="image" src="https://github.com/user-attachments/assets/c82eb077-2dfa-4b29-8e9e-47253ef16e11" />
<img width="794" height="622" alt="image" src="https://github.com/user-attachments/assets/e7b4d1b9-aa0e-4f21-bfe6-fc336e446090" />
<img width="798" height="632" alt="image" src="https://github.com/user-attachments/assets/bfe75665-1537-4b0a-8b18-829eedad2fc6" />
> Run the script from ROOT user 
<img width="792" height="627" alt="image" src="https://github.com/user-attachments/assets/ae964825-2e43-4f0a-b804-b2cdcc451c2d" />
<img width="958" height="624" alt="image" src="https://github.com/user-attachments/assets/98d08eae-30d3-446b-b078-4f32e5e43da4" />
<img width="802" height="637" alt="image" src="https://github.com/user-attachments/assets/6e5a9f7c-fcf9-4d26-a350-40377bc41336" />
<img width="803" height="632" alt="image" src="https://github.com/user-attachments/assets/1bd36a28-5660-49b6-8bfd-7aba3c7d9918" />

## Configure ASM Disk groups

* The grid installer allows you to only create one diskgroup (CRS). We need to start the asmca utility in order to create DATA and FRA diskgroup which are required for database installation. Click on Create

> From Grid User
<img width="652" height="57" alt="image" src="https://github.com/user-attachments/assets/9fb8a0a3-001b-4b44-8ff5-694ad7f980d0" />
<img width="959" height="633" alt="image" src="https://github.com/user-attachments/assets/3125447e-a44f-40bb-8b54-a2b776e19c99" />
<img width="953" height="627" alt="image" src="https://github.com/user-attachments/assets/15a7bb52-7e78-4e5d-b907-731e7ba567c2" />
<img width="955" height="633" alt="image" src="https://github.com/user-attachments/assets/adec23f0-9826-4eac-affb-15d9b3eae125" />
<img width="945" height="630" alt="image" src="https://github.com/user-attachments/assets/5ddb71b7-9602-48f9-8d21-e133b1a0d685" />

# Step:-5 ------- Install Oracle Software
* Edit Oracle user bash profile 
> From ORACLE user
<img width="589" height="73" alt="image" src="https://github.com/user-attachments/assets/7991eb32-06c1-4eae-a82e-6667680b2714" />
<img width="873" height="655" alt="image" src="https://github.com/user-attachments/assets/20b56cab-54e8-4860-a9b4-f901f793790a" />

## Execute the Bash_Profile

<img width="638" height="160" alt="image" src="https://github.com/user-attachments/assets/81d1e9f8-b8b1-4ee8-a970-9e2e2181287d" />

## Now from ROOT user Unzip the Oracle 19c software under oracle home
<img width="1152" height="381" alt="image" src="https://github.com/user-attachments/assets/d44a7799-5a49-4e03-99a7-6e85f2772bfd" />

## From ORACLE user 
<img width="660" height="41" alt="image" src="https://github.com/user-attachments/assets/dac71056-7814-4795-9ad3-1e5cc59f5ff1" />
<img width="802" height="631" alt="image" src="https://github.com/user-attachments/assets/be3b6f0c-d3fa-4913-abb4-fb26b9be6b88" />
<img width="799" height="635" alt="image" src="https://github.com/user-attachments/assets/19e00c4a-13c1-4b5c-99b4-cbbd91733f48" />
<img width="804" height="629" alt="image" src="https://github.com/user-attachments/assets/6293b8d3-5e42-4010-8c46-6b6e927cda77" />
<img width="800" height="633" alt="image" src="https://github.com/user-attachments/assets/46c9f9d8-6f3f-4852-82ba-317975f4f281" />
<img width="799" height="630" alt="image" src="https://github.com/user-attachments/assets/90fb9a8e-386a-4724-af59-4242972b2f39" />
<img width="800" height="635" alt="image" src="https://github.com/user-attachments/assets/fc3915c7-b069-4c62-b8a3-ace062710667" />
<img width="799" height="634" alt="image" src="https://github.com/user-attachments/assets/901e15da-ae42-41e6-8338-5e87cb0a6354" />
<img width="802" height="637" alt="image" src="https://github.com/user-attachments/assets/6bae52ab-3df8-4f13-b160-4a4de3335e80" />
<img width="801" height="634" alt="image" src="https://github.com/user-attachments/assets/eb169b42-1c1a-4641-853f-e1226b978a25" />
<img width="801" height="630" alt="image" src="https://github.com/user-attachments/assets/5655578c-563a-4434-acd0-ee1db5484120" />
<img width="800" height="628" alt="image" src="https://github.com/user-attachments/assets/a01843af-74b9-48a6-91eb-cc9a42525201" />
<img width="804" height="628" alt="image" src="https://github.com/user-attachments/assets/5533f46d-c04d-4430-81fd-a152589eb3da" />
<img width="801" height="629" alt="image" src="https://github.com/user-attachments/assets/d6445728-ba12-4184-b066-dfea1619d0ff" />
<img width="801" height="634" alt="image" src="https://github.com/user-attachments/assets/f0b58a79-1e87-4ecb-b873-135338af955a" />
<img width="804" height="630" alt="image" src="https://github.com/user-attachments/assets/7f390daf-daa2-4bc6-a7b6-6761683296a2" />
<img width="796" height="633" alt="image" src="https://github.com/user-attachments/assets/71102e3b-a3dd-465b-be9a-a858d935fb89" />
<img width="798" height="629" alt="image" src="https://github.com/user-attachments/assets/67bbacf8-b13b-4067-85cc-c353d15d6bd1" />
<img width="1356" height="751" alt="image" src="https://github.com/user-attachments/assets/9fa3cb21-c016-472e-95eb-5ec84a3a0d58" />
## Run this script from ROOT user 
<img width="1047" height="406" alt="image" src="https://github.com/user-attachments/assets/34813418-579c-4645-9076-8916a599432c" />
<img width="793" height="629" alt="image" src="https://github.com/user-attachments/assets/7606b18a-68ba-45fd-a5df-2e8005ccfde3" />







