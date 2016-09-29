## Question:
Object detection and boundary boxing the detected objects.
 
## Implementation
The program written in Python uses Tensorflow and its associated frameworks to detect object in images. For training the model, brainwash dataset is used. 

## Tools/Frameworks
Tensorflow

Python/Jupyter-IPython

Tensorbox

GoogLeNet

Brainwash dataset

## Screenshots:

###Training

![](https://cloud.githubusercontent.com/assets/16812117/18941026/f5eaef9e-85d2-11e6-9910-b1cee31bdeeb.png)

###Visualization using Tensorboard

![](https://cloud.githubusercontent.com/assets/16812117/18941050/3b5d2632-85d3-11e6-816b-b0f202461c67.PNG)



![](https://cloud.githubusercontent.com/assets/16812117/18941072/735f311a-85d3-11e6-84bd-b349ab2c3bfd.png)



![](https://cloud.githubusercontent.com/assets/16812117/18941101/bba58352-85d3-11e6-9135-b14c64b8e30a.png)

### Evaluation IPython notebook

The model is trained for only 40 hours, it isn't producing good enough results. But once the training is complete, it can be tested using the IPython notebook.

![](https://cloud.githubusercontent.com/assets/16812117/18941133/0f398a86-85d4-11e6-9226-1e56bad4ca31.png)

##References: This system uses various frameworks and data sets found in the following links.

1. http://tensorflow.org/

2. https://github.com/tensorflow/tensorflow

3. https://github.com/Russell91/TensorBox/tree/master/utils

4. Stewart, Russell, and Mykhaylo Andriluka. "End-to-end people detection in crowded scenes." arXiv preprint arXiv:1506.04878 (2015).

5. http://datasets.d2.mpi-inf.mpg.de/brainwash/brainwash.tar

6. http://www.vision.caltech.edu/Image_Datasets/CaltechPedestrians/index.html