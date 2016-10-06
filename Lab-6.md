## Question:
Exploring Kafka and Storm implementations for Tensorflow.
 
## Implementation
I have researched various Python implementations of Kafka, PyPi Kafka, Kafka-Python and Confluent Kafka. PyPi Kafka is official implementation and I could start Consumer and Producer, but when I tried to use it with Tensorflow, the entire system broke including my previous running version of Tensorflow. Distributed Tensorflow is much better suited for implementations of Tensorflow, so I am currently working on that. My code is currently broken, I will update screenshots when it is up and running again.

##References: This system uses various frameworks and data sets found in the following links.

1. https://www.tensorflow.org/versions/r0.11/how_tos/distributed/index.html

2. https://github.com/dpkp/kafka-python

3. https://pypi.python.org/pypi/pykafka

4. https://github.com/confluentinc/confluent-kafka-python