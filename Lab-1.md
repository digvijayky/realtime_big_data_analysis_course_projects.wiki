## Question:
Spark program to count sentences and displaying them in sorted order.

## Implementation:
The program to count sentences in a file is written in Scala. The structure of program is as follows:

1. Spark is run in local mode, configured to use 8 logical cores and 8 GB of memory. 

2. A text file containing few sentences from a Wikipedia article is read as an RDD[String]. As the size of input file is low, the RDD is partitioned to just 2 partitions. 

3. A map transformation is performed on input RDD[String] which produces [sentence,1] as [key,value] pairs. The sentences are aggregated using reduceByKey transformation (reduceByKey performs shuffle, which is an expensive operation, but since number of partitions in RDD is low, difference in performance will be negligible) to produce [sentence, count] pairs. 

4. The output from above operation is further sorted by using 'sortByKey' transformation, to output sentences in sorted order.

5. A third map transformation is performed on input RDD[String] which produces [sentence,1] as [key,value] pairs and it is followed by a count action, to count total number of sentences in the input file.

## Screenshots:

###Input file:

![Input file](https://cloud.githubusercontent.com/assets/16812117/18145080/424c003a-6f8f-11e6-90c3-953c619a9945.png)

###Sentence count:
![sentence count](https://cloud.githubusercontent.com/assets/16812117/18145286/2bb7414e-6f90-11e6-9487-5e015d81f79f.png)

###Sorted sentences:
![sorted sentences](https://cloud.githubusercontent.com/assets/16812117/18145299/320f1ee0-6f90-11e6-8813-c5493006ad1e.png)

###Total count of sentences:
![total count of sentences](https://cloud.githubusercontent.com/assets/16812117/18145287/2bb7fb5c-6f90-11e6-944b-ce9ebe8cbc7c.png)

###Spark web UI:
![spark web UI](https://cloud.githubusercontent.com/assets/16812117/18145900/cbd25900-6f92-11e6-984b-3bcaa31d533f.png)

##References:

1. http://spark.apache.org/docs/latest/programming-guide.html

2. [data reference] https://en.wikipedia.org/wiki/Dina_Katabi 
