## ORACLEDB-EX-03
This repository contains my solutions for ORACLEDB-EX-02 and ORACLEDB-EX-03 assignments. The goal was to set up an Oracle Database instance inside a Docker container, connect via SQLPlus, and then use Oracle SQL Developer to create a sample table.

## Steps Completed

	1.	Verified Oracle Instance
	•	Ensured my Oracle XE container from EX-02 was running on localhost:1521.
 
	2.	SQL Developer Connection
	•	Host: localhost
	•	Port: 1521
	•	Service Name: FREEPDB1 (for Oracle 23c Free) or XEPDB1 (for Oracle XE 21c)
	•	Username: sys (Role: SYSDBA) or system
	•	Password: ORACLE
 
	3.	Created the BOOK Table

 ## Screenshots
 
 <img width="567" height="323" alt="Screenshot 2025-09-17 at 14 42 28" src="https://github.com/user-attachments/assets/b147eca7-b46f-451f-a036-798e6a98b72d" />


 ## Verification

 SELECT * FROM BOOK;

Expected output: no rows selected
<img width="574" height="84" alt="Screenshot 2025-09-17 at 14 54 41" src="https://github.com/user-attachments/assets/7dc63d14-be56-4137-a81c-a16201870c34" />

BOOK table appeared under Tables in SQL Developer schema view.
