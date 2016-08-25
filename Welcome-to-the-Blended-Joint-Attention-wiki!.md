### Introduction

The Distributed Little Red Hen Lab is a global laboratory and consortium for research into multimodal communication. For more information, visit their [homepage](redhenlab.org). As a part of it, I was to build a platform to segregate different aspects of human behavior that would affect Blended Classical Joint Attention.

### Contents

* [Idea](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#idea)
* [Algorithms](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#algorithms)
* Overview
* Dependencies and Makefiles
* Detailed explanation of code

### Idea

Since studying human behavior is a very complex task, I followed the general divide and conquer approach. Moving from human behavior to eye movement, posture recognition, head pose etc. The idea was to create an automated process to extract these entries and then manually classify the scenes as different instances of [BCJA](http://www.redhenlab.org/home/the-cognitive-core-research-topics-in-red-hen/the-barnyard/blended-classic-joint-attention). Why is this automation necessary? Red-Hen Lab issues and records huge amounts of television data from different sources around the world everyday. Manual annotation of such data with such aspects is a very tough task, but was necessary for further research. Red-Hen Lab has two primary goals. Its main goal is theory. Its second goal is the development of new computational, statistical, and technical tools to assist research into multimodal communication. Combining these two to create a tool that would benefit both of these seemed like a pleasant idea. 

### Algorithms

This article is a very brief explanation of the algorithms used. For detailed explanation visit the [project report]().
#### Face detection

For profile and frontal face detection, [Viola-Jones Haar classifier](http://www.vision.caltech.edu/html-files/EE148-2005-Spring/pprs/viola04ijcv.pdf) was used. To accelerate the detection rate, [template matching](https://tev-static.fbk.eu/TeV/Publications/VisMac2008.pdf) was then enforced.

#### Emotion recognition

Recognizing different emotions (sad, happy, surprised, neutral etc.) using a CNN classifier. The classifier was built of 60 feature points that were extracted in a different process. To read more about convolutional neural nets. visit [here](http://ufldl.stanford.edu/tutorial/supervised/ConvolutionalNeuralNetwork/) 

#### Gaze direction algorithm

Gaze direction detection is one of the tougher problems of Computer Vision. The process included extracting area spread around the eye using a Haar classifier and then threshold the image. Then we were left with detecting the blob for the iris. Using Fabian Timm and Erhardt Barth accurate eye centre localisation paper, which calculates of products  gradients.

#### Context recognition

Work was done using two major algorithms here. Firstly, good features to track was used to detect good features in vicinity of the presenter and how they change over time. Secondly the [Lucas-Kanade](http://robots.stanford.edu/cs223b04/algo_tracking.pdf) feature tracker was implemented.

#### Scene continuity
#### 
#### 
