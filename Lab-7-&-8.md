## Question:
Extract keyframes from video, send them over to Storm and perform analysis.
 
## Implementation
My implementation is as follows:

1. Key frames are extracted from videos and send over to a server setup using "Tensorflow Serving".

2. The server has our latest trained model checkpoint. It will process our frame using on that model and return the output. 

3. We annotate our videos based on that output.

Here "Tensorflow Serving" is playing the part of Storm and gRPC framework is playing the part of Kafka.

Further I am also planning to make this system to learn in real-time. The idea so far is to start building model on new data as it arrives starting from previous checkpoint. For example, we train the model for 125,000 steps and save it as a checkpoint. As new data arrives, the training is resumed, we start training from 125K checkpoint. 

The entire system has to be setup and configured, build models are too large (around 100 GB) to be pushed onto GitHub. I will upload sample checkpoints towards end of the project.

Video: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3aff3959-f69d-4573-9c19-a0af0623d1e3

##References: 

1. https://tensorflow.github.io/serving/

2. http://www.grpc.io/

3. https://www.tensorflow.org/versions/r0.11/how_tos/distributed/index.html