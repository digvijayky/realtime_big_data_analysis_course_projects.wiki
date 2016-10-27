## Question:
Build a real-time audio recognition framework.

##Implementation
Currently my implementation is as follows:

1. A network is built with inspiration from [Deep Mind's paper] (https://arxiv.org/pdf/1609.03499.pdf) and [Igor Babuschkin] (https://github.com/ibab) conception of the [network] (https://github.com/ibab/tensorflow-wavenet). A model is trained on RAW audio files. The dataset I have used for training is [VCTK corpus] (http://homepages.inf.ed.ac.uk/jyamagis/page3/page58/page58.html). This corpus contains 400*109 RAW audio recordings and text files of 400 sentences read by each of 109 speakers. 

2. A server has been setup using Tensorflow Serving. The server has the latest trained model checkpoint and accepts incoming requests in the form of audio files. 

3. The model recognizes speech and generate text from speech. Currently, the system is not meant for classification of speech.

The idea is to extract audio streams from videos and send them over to Tensorflow server and recognize speech in the video. My previous work on this project can caption videos. The current state of the project is thus having two separate systems for working on audio and video frames. Hopefully, I will figure out a way to integrate them together. "Tensorflow Serving" is playing the part of Storm and gRPC framework is playing the part of Kafka.

Video: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a75b607a-d023-4485-977a-562b91990ca2

##References: 

1. https://arxiv.org/pdf/1609.03499.pdf

2. https://github.com/ibab/tensorflow-wavenet

3. https://deepmind.com/blog/wavenet-generative-model-raw-audio/

4. http://homepages.inf.ed.ac.uk/jyamagis/page3/page58/page58.html