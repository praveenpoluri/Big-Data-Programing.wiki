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
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task2/load_data.PNG)

### Select query to list the total number of medals won by each country in swimming
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task2/oly-swim-group.PNG)
### Select query to know Which country got medals for Shooting, year wise classification
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task2/oly-shoot-in.PNG)
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task2/oly-country-year-shoot.PNG)

## Task3:

### Created three tables Movies, Ratings, Users and loaded data into tables correspondingly.

Movies Table Creation and data loading queries:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/create-movies.PNG)
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/load-movies-data.PNG)

Ratings Table Creation and data loading:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/create-ratings-table.PNG)
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/load-data-ratings.PNG)

### Select query to List all movies with genre of movie is “Action” and “Drama”
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/action-drama.PNG)

### Select query to List movie ids of all movies with rating equal to 5
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/movie-id-rating.PNG)

### Find top 11 average rated "Action" movies with descending order of rating.
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/icp4/task3/task%203-last-query.PNG)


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
Video URL: https://umkc.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%22c2c157cd-db25-444e-baf2-ab66011e73bd%22