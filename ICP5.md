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

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp5/importing-into-sqoop-emp.PNG)



             
           