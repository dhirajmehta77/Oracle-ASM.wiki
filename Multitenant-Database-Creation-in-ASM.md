# Multitenant and ASM Relationship

ASM and Multitenant architecture work together, but they solve different problems:
* ASM manages storage
* Multitenant manages database architecture
In a multitenant environment, ASM is the storage layer used by the Container Database (CDB) and all Pluggable Databases (PDBs).

# High-Level Architecture
<pre>
ASM Disk Groups
      ↓
Container Database (CDB)
      ↓
PDB1     PDB2     PDB3
</pre>
* ASM stores all physical database files
* CDB and PDBs share the same ASM-managed storage

# How to configure Multitenant in ASM 

* first of all we have to set the environment and run the database configuration assistant

> step - 1
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/17a5dac0-1be7-4922-9d2a-f660f6127bb4" />

> step - 2 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b19f8361-769b-45b9-8724-945b8c88ac8b" />

> step - 3 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3e65b857-abf9-4bde-9bdd-dfb87e733fe0" />

> step - 4
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5f4d3d4d-e5a7-42e3-b8c8-d82e833045a0" />

> step - 5
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ca341dfd-8b1b-45e8-97b6-ffc6604ac519" />
<img width="717" height="515" alt="image" src="https://github.com/user-attachments/assets/724d90b0-cd32-4692-a985-0e04eb911129" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7d0e9a82-900d-4134-9689-c289c0bd491f" />

> step - 6
<img width="1363" height="765" alt="image" src="https://github.com/user-attachments/assets/5ca1ec24-ff93-4202-9c81-d58073004c33" />
<img width="703" height="494" alt="image" src="https://github.com/user-attachments/assets/8babb2bd-b063-4dde-8710-3acc464c5a22" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b319e829-240b-45eb-a0e6-35a88565a94a" />

> step - 7
<img width="1366" height="765" alt="image" src="https://github.com/user-attachments/assets/030da51e-cc7a-456f-9160-f25e66daec8d" />


> step - 8
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/286bb1f1-3114-4195-884a-f336291c2370" />

> step - 9
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/71e8f8c0-459b-467e-bb68-46b8643b54f8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91bb700a-c58c-4190-ae7e-c0d8fc2288fc" />

> step - 10 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/825c8654-5e1b-4b3a-922e-6a193fe9069f" />

> step - 11
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/edda1511-693b-465d-b6e4-98b9bfd2562f" />

> step - 12 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a4e2778e-31cf-4b35-b0be-c03236745be4" />

> step - 13
<img width="1366" height="760" alt="image" src="https://github.com/user-attachments/assets/b16a3dfb-7857-4015-9db6-d6a883f37771" />

> step - 14 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/930b7c6b-9bf9-47b1-afc3-95a4f9a31c9d" />

> step - 15
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9496d9bb-8e95-410c-8f8f-afa637089d36" />














