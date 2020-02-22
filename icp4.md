## Aim: To create Hive Tables, load data into tables and running various select queries on created tables.
### Introduction:
Hive: Hive is an ETL and data warehouse tool on top of Hadoop ecosystem and used for processing structured and semi structured data. Hive is a database present in Hadoop ecosystem performs DDL and DML operations, and it provides flexible query language such as HQL for better querying and processing of data.
In this ICP i have created tables like Petrol, olympics, movies, ratings, users and loaded data into them accordingly. I ran various select statements as per given icp on all given tables.
## Tools Used:
*  Hadoop
* Cloudera
* Hive

## Tasks:

## Task 1: To create Petrol Table, Load data  into it and to run various select queries on the data.

### Creating Petrol table and loading data:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/create_table.PNG)
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/load-data.PNG)
### Select query to know what is the total amount  of petrol in volume  sold by every distributor :
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/Petr-dis-tot-vol-1.PNG)
### Select query to know Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/Petr-dis-top10.PNG)

### Select query to Find real life 10 distributor name who sold petrol in the least amount.
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/petro-least-10-dist.PNG)

### Select query to know the List of all distributors who have this difference, along with the year and the difference which they have in that year
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task1/petro-vol_in-vol_out.PNG)

##Task 2:

### Created Olympics table and loaded data into it.
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task2/create-table.PNG)
References:
* https://umkc.app.box.com/s/tnh9hy58qz83sverj0zwuew80rl2xd3v
* https://umkc.app.box.com/s/dsk1yen0a3m27edtgcl3gxkfpxj0fa2s

Limitations of Apache Hive:
* Apache hive does not offer real-time queries and row level updates.
* Latency of Apache Hive queries is generally very high.
* Limited subquery support.
* No support for materialized view.
* update or delete operations are not supported in hive.
* Not designed for OLTP(online transitional process).

### Result:
Ran all the Hive queries successfully.