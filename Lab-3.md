## Question:
Main frame detection and video annotation using Clarifai API.
 
## Implementation:
The program written in Java uses OpenIMAJ to detect main frames and Clarifai API to detect entities and the confidence of each prediction. 

The structure of the program is as follows:

1. OpenIMAJ is used to initially extract all the frames in a video taken from Archive.org and then to detect main frames.

2. The video and main frames are then sent to Clarifai using their official Java API client and for each main frame tags and corresponding confidence scores are detected. 

3. A video is then generated using tags and main frames using Xuggle.


## Screenshots:

###Input video:

https://github.com/digvijayky/Real-time-big-data-analytics/blob/master/lab%203/data/input/inputVideo.mkv

###Main Frames generated:

![Main Frames](https://cloud.githubusercontent.com/assets/16812117/18538449/c080d0b2-7ad3-11e6-83b7-f80ea138a320.jpg)

![Main Frames](https://cloud.githubusercontent.com/assets/16812117/18538450/c0817274-7ad3-11e6-878e-f20c209f83f8.jpg)

![Main Frames](https://cloud.githubusercontent.com/assets/16812117/18538451/c08286fa-7ad3-11e6-89d5-cf69a58bdbd5.jpg)

###Tags for mainframes from Clarifai API:

![Tags](https://cloud.githubusercontent.com/assets/16812117/18538521/7831879c-7ad4-11e6-99e1-89e6904f38e2.png)

![Tags](https://cloud.githubusercontent.com/assets/16812117/18538523/7832d106-7ad4-11e6-9d46-6c5401b795d6.png)

![Tags](https://cloud.githubusercontent.com/assets/16812117/18538522/7832c094-7ad4-11e6-842c-e19702b4df54.png)

###Video generated:

![Video generated](https://cloud.githubusercontent.com/assets/16812117/18538443/c075ae44-7ad3-11e6-8996-51857edee723.jpg)

![Video generated](https://cloud.githubusercontent.com/assets/16812117/18538446/c0781b16-7ad3-11e6-9ee0-6fa21989c8c8.jpg)

![Video generated](https://cloud.githubusercontent.com/assets/16812117/18538444/c0761334-7ad3-11e6-81b0-b14edad34045.jpg)

###MapReduce diagram:

![Filtered 4-Grams containing word "MIT"](https://cloud.githubusercontent.com/assets/16812117/18337499/e23c657c-7556-11e6-9fe6-d677371dba38.png)

##References:

1. http://openimaj.org/

2. https://docs.oracle.com/javase/tutorial/2d/images/index.html

3. [data reference] https://archive.org/details/TheInternetsOwnBoyTheStoryOfAaronSwartz

4. http://www.xuggle.com/

5. https://examples.javacodegeeks.com/desktop-java/xuggler/create-video-from-image-frames-with-xuggler/

6. https://github.com/Clarifai/clarifai-java

7. https://developer.clarifai.com/guide/tag#tag
