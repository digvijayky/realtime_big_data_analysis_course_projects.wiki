## Question:
Build a real-time processing system from start to end.

##Implementation

The system has several steps as follows:
1. Incoming videos are divided into image frames and audio data using tensorflow python libraries.

2. The image frames are sent to a Tensorflow Server which has been setup to have the latest deep learning trained checkpoint. It accepts image frames and generates a caption for each frame. Audio data is similarly sent to another server which has audio-data trained model. It accepts audio data and recognizes speech, tone and context from audio.

4. At present the system does image and audio recognition separately. I still have to write code to merge them together.

Although I am trying to implement audio recognition aspect of project, the main focus of my project is to achieve higher accuracies only in image recognition and captioning part. For this increment as well, I focused more on training with different video datasets with distributed tensorflow, and only partly focused on audio recognition part. 

##References: 

1. https://arxiv.org/pdf/1609.03499.pdf

2. https://tensorflow.github.io/serving/

3. https://www.tensorflow.org/versions/r0.11/how_tos/distributed/index.html

4. https://deepmind.com/blog/wavenet-generative-model-raw-audio/