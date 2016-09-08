## Question:
Spark Map Reduce program to generate N-Grams from a input text file and filter them by using any key word.
 
## Implementation:
The program to generate and filter N-Grams in a text file is written in Scala. 

Transformations used:
map
filter
flatMap

Actions used:
take
foreach

The structure of the program is as follows:

1. Spark is run in local mode, configured to use 8 logical cores and 8 GB of memory. 

2. A text file containing few sentences from a Wikipedia article is read as an RDD[String]. As the size of input file is low, the RDD is partitioned to just 2 partitions, and later converted into Iterator[String] for easy manipulation.

3. A value for "n" in "n-gram" is input to the program. A map transformation is performed on input which produces [word,1] as [key,value] pairs. A sliding window is passed over these key value pairs and based upon the input size of N-Gram, n, flatMap transformation is used to generated possible all N-Grams. This is a very expensive operation.

4. The generated N-grams from sliding window operation is filtered through "filter" transformation using N-Gram size, and a sample 15 elements is chosen using "take" action and since they are in form Iterator[List(String)], they are iterated using "foreach" action and output is displayed on the console.

5. Another operation, filtering the n-grams, is done after above operation and using contains[filterWord]. 

## Screenshots:

###Input file:

![Input file](https://cloud.githubusercontent.com/assets/16812117/18336556/cb84c6b6-754d-11e6-94d7-f59c5fff9e38.png)

###NGrams generated - Trigrams:

![NGrams generated - Trigrams](https://cloud.githubusercontent.com/assets/16812117/18336386/6bc302e8-754c-11e6-8e96-d1a744959b05.png)

###NGrams generated - 5-grams:

![NGrams generated - 5-grams](https://cloud.githubusercontent.com/assets/16812117/18336387/6bc3456e-754c-11e6-818d-aeb262394fc8.png)

###Filtered 5-Grams containing word "Hopper":

![Filtered 5-Grams containing word "Hopper"](https://cloud.githubusercontent.com/assets/16812117/18336385/6bc2b31a-754c-11e6-8eb7-d583f9ffa79a.png)

###Filtered 4-Grams containing word "MIT":

![Filtered 4-Grams containing word "MIT"](https://cloud.githubusercontent.com/assets/16812117/18336388/6bc3ba30-754c-11e6-8a63-e835867ad6e9.png)

###Filtered 4-Grams containing word "MIT":

![Filtered 4-Grams containing word "MIT"](https://cloud.githubusercontent.com/assets/16812117/18337499/e23c657c-7556-11e6-9fe6-d677371dba38.png)

##References:

1. Berberich, Klaus, and Srikanta Bedathur. "Computing n-gram statistics in MapReduce." Proceedings of the 16th International Conference on Extending Database Technology. ACM, 2013.

2. http://spark.apache.org/docs/latest/programming-guide.html

3. [data reference] https://en.wikipedia.org/wiki/Dina_Katabi 
