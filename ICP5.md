 # SQOOP:
## Introduction:
Sqoop is a tool designed to transfer data between Hadoop and relational database servers. It is used to import data from relational databases such as MySQL, Oracle to Hadoop HDFS, and export from Hadoop file system to relational databases.
Sqoop works with relational databases such as : Teradata, Oracle, MySQL, PostgreSQL and etc.
Many organizations deploy Hadoop to analyze vast stream of information •W hen Big Data storages and analyzers of the Hadoop ecosystem came into picture•W e need some tool to import and export from big data storages to external world•Here, Sqoop occupies a place in the Hadoop ecosystem to provide feasible interaction between relational database server and Hadoop’s HDFS.

## Aim: 
To import and export Tables from MySql to HDFS, create hive tables using hql and import and export tables to Relational Databases from hive tables using sqoop.    

## Tools:
* Hive
* Linux
* Sqoop
* MySql

## Tasks:

### Task 1:
Use Sqoop to import and export mySQL Tables to HDFS.For this first we need to start MySql on commandline.

To import MySql following command should be run :

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/connect-sql.PNG)              

To connect to database:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/connect-db.PNG)

created database sqoop with following query:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/sql-createdb-sqoop.PNG)

Now create a table in MySql using the following query:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/create%20table-emp-sql.PNG)

Inserted data into table emp with following query:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/mysql-emp-insert.PNG)

Show table:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/mysql-emp-table-show.PNG)

Import table to HDFS using SQOOP from MySql:
Sqoop tool ‘import’ is used to import table data from the table to the Hadoop file system as a text file or a binary file

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/importing-into-sqoop-emp.PNG)

We can specify the target directory while importing table data into HDFS using the Sqoop import tool.
Following is the syntax to specify the target directory as option to the Sqoop import command.

sqoop import \
--connect jdbc:mysql://localhost/userdb \ --username root \ --table emp_add \ --m 1 \ --target-dir /queryresult


Command below shows the table got imported hdfs:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/listing-emp-table.PNG)

We can import a subset of a table using the ‘where’ clause in Sqoop import tool. It executes the corresponding SQL query in the respective database server and stores the result in a target directory in HDFS.
Example:

* sqoop import \
--connect jdbc:mysql://localhost/userdb \
--username root \
--table emp_add \
--m 1 \
--where “city =’sec-bad’” \
--target-dir /wherequery

### Task2: 
Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

As is the case with scripts in other languages such as SQL, Unix Shell etc., Hive scripts are used to execute a set of Hive commands collectively. This helps in reducing the time and effort invested in writing and executing each command manually.

Open a terminal in your Cloudera CDH4 distribution and give the below command to create a Hive Script.
command: gedit filename.sql

we can write the queries in the filex.sql file and you can run it on hive using the following command.
Here tables-schema.hql is the hql file which is in the downloads folder of my vm.

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/hql-file.PNG)

we can run the hql file using following command:

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/hive-query%20file.PNG)

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/hive-query-file-2.PNG)


             
           