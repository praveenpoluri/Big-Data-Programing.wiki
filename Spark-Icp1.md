# Spark

## Aim:
To apply Transformations and Actions on input text file in MapReduce paradigm. To apply secondary sort on input text, operations in reduce phase.
## Introduction : 
Apache Spark is an open-source cluster computing system that provides high-level API in Java, Scala, Python and R. It can access data from HDFS, Cassandra, HBase, Hive, Tachyon, and any Hadoop data source. And run in Standalone, YARN and Mesos cluster manager.
Apache Spark is a general-purpose & lightning fast cluster computing system. It provides a high-level API. For example, Java, Scala, Python, and R. Apache Spark is a tool for Running Spark Applications. Spark is 100 times faster than Bigdata Hadoop and 10 times faster than accessing data from disk.
Spark is written in Scala but provides rich APIs in Scala, Java, Python, and R.
Hadoop MapReduce can only perform batch processing.
Apache Storm / S4 can only perform stream processing.
Apache Impala / Apache Tez can only perform interactive processing
Neo4j / Apache Giraph can only perform graph processing
Hence in the industry, there is a big demand for a powerful engine that can process the data in real-time (streaming) as well as in batch mode. There is a need for an engine that can respond in sub-second and perform in-memory processing.
Apache Spark Definition says it is a powerful open-source engine that provides real-time stream processing, interactive processing, graph processing, in-memory processing as well as batch processing with very fast speed, ease of use and standard interface. This creates the difference between Hadoop vs Spark and also makes a huge comparison between Spark vs Storm.

## Software components used:
* Apache Spark
* Intellij
* JDK
* Scala

## Tasks:

### Task1:

Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

Created a input file and placed it in input directory of wordcount project.

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/input-txt.PNG)

in the wordcount.scala file, made sparkconf setup and assigned it to val sc. Read the input file using sc.textfile() function. Separated words in the text file and placed them in variable words.

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/t1-wik-img2.PNG) 

applied map and reduce operations and placed in val count. Separated words in text file are ordered in ascending and printed first three words using the take function.

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/t1-wik-img-3.PNG)

Seperated each letter and got the count of each letter in the text file and printed it.

![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/t-wik-img-4.PNG)

Outputs:

Letter count by key:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/letter-count-by-key.PNG)

Wordcount by key:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/word-count-by-key.PNG)

### Task2:
Secondary sort on sort text file which is in input directory.

sort.txt text file:
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/t2-wik-img-1.PNG)
Below is the code for Inverted index.
![](https://github.com/praveenpoluri/Big-Data-Programing/blob/master/spark-icp1/documents/t2-wik-img-2.PNG)

Limitations of Spark:

* No File Management System. 
* No Real-Time Data Processing. 
* Expensive.
* Small Files Issue.
* Latency.
* The lesser number of Algorithms

References:

Conclusion:
Performed various transformations and actions using Apache Spark.




