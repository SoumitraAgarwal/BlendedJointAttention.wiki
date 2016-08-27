### Introduction

The Distributed Little Red Hen Lab is a global laboratory and consortium for research into multimodal communication. For more information, visit their [homepage](redhenlab.org). As a part of it, I was to build a platform to segregate different aspects of human behavior that would affect Blended Classical Joint Attention.

### Contents

* [Idea](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#idea)
* [Algorithms](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#algorithms)
* [Overview](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#overview)
* [Dependencies](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#dependencies)
* [Explanation of code usage and integration](https://github.com/SoumitraAgarwal/BlendedJointAttention/wiki/Welcome-to-the-Blended-Joint-Attention-wiki!#explanation-of-code-usage-and-integration)

### Idea

Since studying human behavior is a very complex task, I followed the general divide and conquer approach. Moving from human behavior to eye movement, posture recognition, head pose etc. The idea was to create an automated process to extract these entries and then manually classify the scenes as different instances of [BCJA](http://www.redhenlab.org/home/the-cognitive-core-research-topics-in-red-hen/the-barnyard/blended-classic-joint-attention). Why is this automation necessary? Red-Hen Lab issues and records huge amounts of television data from different sources around the world everyday. Manual annotation of such data with such aspects is a very tough task, but was necessary for further research. Red-Hen Lab has two primary goals. Its main goal is theory. Its second goal is the development of new computational, statistical, and technical tools to assist research into multimodal communication. Combining these two to create a tool that would benefit both of these seemed like a pleasant idea. 

### Algorithms

This article is a very brief explanation of the algorithms used. For detailed explanation visit the [project report](https://drive.google.com/open?id=0B6d2sIRFL4nZWkZuM0oybDktWjQ).
#### Face detection

For profile and frontal face detection, [Viola-Jones Haar classifier](http://www.vision.caltech.edu/html-files/EE148-2005-Spring/pprs/viola04ijcv.pdf) was used. To accelerate the detection rate, [template matching](https://tev-static.fbk.eu/TeV/Publications/VisMac2008.pdf) was then enforced.

#### Emotion recognition

Recognizing different emotions (sad, happy, surprised, neutral etc.) using a CNN classifier. The classifier was built of 60 feature points that were extracted in a different process. To read more about convolutional neural nets. visit [here](http://ufldl.stanford.edu/tutorial/supervised/ConvolutionalNeuralNetwork/) 

#### Gaze direction algorithm

Gaze direction detection is one of the tougher problems of Computer Vision. The process included extracting area spread around the eye using a Haar classifier and then threshold the image. Then we were left with detecting the blob for the iris. Using Fabian Timm and Erhardt Barth accurate eye centre localisation paper, which calculates of products  gradients.

#### Context recognition

Work was done using two major algorithms here. Firstly, good features to track was used to detect good features in vicinity of the presenter and how they change over time. Secondly the [Lucas-Kanade](http://robots.stanford.edu/cs223b04/algo_tracking.pdf) feature tracker was implemented.

#### Scene continuity

Simple computer vision technique to create a threshold of pixels which do not change for a certain amount on time is built and is put into the background. When the change crosses a certain threshold, scene change is reported. This algorithm is just a moderation of the state of the art background subtraction methods.

#### Facial Landmark detection

Detecting major facial landmarks, which is useful for Gaze direction and Emotion recognition. Pre-built python library `Dlib` was used to create a mat of human facial features, with a little tweaking, which works majorly on gradient boosting.

#### Head pose

An algorithm head pose to gaze direction and independent head pose estimation, via the features tracked in the Facial landmark repository. Only some of the primary features extracted were used.

#### Posture Recognition

Body posture recognition was worked upon using [flowing puppets](http://files.is.tue.mpg.de/black/papers/ZuffiICCV2013.pdf) and Histogram of gradients.Arms and hands are relatively small and can be difficult to localize due to occlusion, motion blur, accidental alignment, ambiguities, poor contrast, etc.

#### Window Size

The size and number of different windows is the giveaway clue to predicting whether Blended Classical Joint Attention exists or not. Thus contour detection and shape matching techniques were used to predict the number of rectangular shapes.

### Overview

This article is about how the code is placed in different repositories. Please refer to `Readme.md` to get an idea about what each of the sub-repositories does. This is a `workshop` repository where all the proposed algorithms are placed and some algorithms are discarded as well. The code explanation would only talk about the algorithms that were finally used. Places where a diverse set of algorithms, the ones that were a little bad at results were placed in a folder `bin`. 

`LFS` support is added in the repository so one must keep track of `.gitattributes`. Another repository where the algorithms to be put in production are placed is [here](https://github.com/RedHenLab/BlendedJointAttentionClean)

### Dependencies

The following dependencies are required to run the scripts in the project. Installation instructions follow:

1. Python 2.7.x
2. Numpy
3. Bob
4. Matplotlib
5. OpenCV (One must check compatibility with python and OS)
6. DLib

#### Installation instructions

* Python 2.7.x

   * First, install some dependencies:

   `sudo apt-get install build-essential checkinstall
    sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev
    libc6-dev libbz2-dev`

   * Then download using the following command:

   `cd ~/Downloads/
   wget http://python.org/ftp/python/2.7.5/Python-2.7.5.tgz`

   * Extract and go to the dirctory:
    
    `tar -xvf Python-2.7.5.tgz
     cd Python-2.7.5`

   * Now, install using the command:
   
    `./configure
    make
    sudo checkinstall`

* Numpy

   * First clone the binary:

    `git clone https://github.com/numpy/numpy
     cd Numpy`

   * To install NumPy run:

    `python setup.py install`

   * To perform an in-place build that can be run from the source folder run:

    `python setup.py build_ext --inplace`

     The NumPy build system uses `distutils` and `numpy.distutils. setuptools` is only used when building via pip or with python `setupegg.py`. Using virtualenv should work as expected.

* Bob

Follow the instructions as stated on the [homepage](https://pypi.python.org/pypi/bob/2.0.5)

* Matplotlib

   * Linux : using your package manager¶
     Debian / Ubuntu : `sudo apt-get install python-matplotlib.`
     Fedora / Redhat : `sudo yum install python-matplotlib.`

* OpenCV

  *Open up a terminal and update the apt-get  package manager followed by upgrading any pre-installed packages:

  `sudo apt-get update
   sudo apt-get upgrade`

  * `sudo apt-get install build-essential cmake git pkg-config`
  The `pkg-config`  is likely already installed, but be sure to include it just in case. We’ll be using git  to pull down the OpenCV repositories from GitHub. The `cmake`  package is used to configure our build.

  * The follow the steps [here](http://www.pyimagesearch.com/2015/06/22/install-opencv-3-0-and-python-2-7-on-ubuntu/)

* DLib

    * First clone the binary:

    `git clone https://github.com/davisking/dlib
     cd dlib`

   * To install Dlib run:
     
    `python setup.py install`
     or type
    `python setup.py install --yes USE_AVX_INSTRUCTIONS`
     if you have a CPU that supports AVX instructions, since this makes some things run faster. 

### Explanation of code usage and integration

Here is the sub-repository wise explanation of different codes that are accepted as the final methods for that objective. The explanations include process to run the code and what each code does.

#### Context

* `Context_good_features.py`

  * @brief Script : Detect good features to track.
  * @param Image input.
  * @return Image output with features marked as red dots.
  * @run by `python Context_good_features.py`

* `Context_good_features_video_pause.py`

  * @brief Script : Detect good features to track.
  * @param Video input.
  * @return Video output with features marked as red dots.
  * @run by `python Context_good_features_video_pause.py`

* `lucas_kanade.py`

  * @brief Script : Detect lucas-kanade features.
  * @param Video input.
  * @return Video output with features marked as multicolored dots.
  * @run by `python lukas_kanade.py`

* `Optical_flow.py`

  * @brief Script : Detect optical flow in real time.
  * @param Video input.
  * @return Video output with features marked as surface plot.
  * @run by `python Optical_flow.py`

#### Emotion recognition

* `webcam-emotions.py`
   
  * @brief Script : Classify different emotions/train to emotions.
  * @param Video input, netFile, recording emotions.
  * @return Video output with labelled emotions.
  * @run by `python webcam-emotions.py --displayWebcam --seeFaces --netFile soumitra.p` or to train `python webcam-emotions.py --displayWebcam --seeFaces --gather_training_data --recording_emotion sad`

#### Face detection

* `Face_Detect(Frontal).py`

  * @brief Script : Detect frontal faces in real time.
  * @param Video input/Haar cascade.
  * @return Video output with faces marked with squares.
  * @run by `python python Face_Detect\(Frontal\).py`

* `Face_Detect(Profile).py`

  * @brief Script : Detect profile faces in real time.
  * @param Video input/Haar cascade.
  * @return Video output with faces marked with squares.
  * @run by `python Face_Detect\(Profile\).py`

* `Face_Detect_Template_Matching.py`

  * @brief Script : Detect frontal faces in real time accelerated with template matching.
  * @param Video input/Haar cascade.
  * @return Video output with faces marked with squares, `frame_number`.
  * @run by `python Face_Detect_Template_Matching.py`


#### Facial features

* `Facial_landmark.py`

  * @brief Script : Detect 60 key facial feture points using `dlib`.
  * @param Video input.
  * @return Video output with features marked with red dots.
  * @run by `python Facial_landmark.py`

#### Gaze direction

`bin`, `blob`, `Supporting scripts` contain scripts which were discarded or parts of which were used.

* `Gaze_direction.py`

  * @brief Script : Detect single eye gaze direction using monocular camera.
  * @param Video input.
  * @return Video output with gaze direction masked with blue lines.
  * @run by `python Gaze_direction.py`

* `Gaze_direction_cross.py`

  * @brief Script : Detect gaze direction in video using cross-race.
  * @param Video input.
  * @return Video output with gaze direction masked with blue lines.
  * @run by `python Gaze_direction_cross.py`

* `Gaze_direction_dlib.py `

  * @brief Script : Detect gaze direction in video using Fabian Timm and Erhardt Barth algorithm.
  * @param Video input.
  * @return Video output with gaze direction marked with blue lines and eye corners as red dots, eye vector.
  * @run by `python Gaze_direction_dlib.py`

#### Gesture recognition


* `WorldFrequency.py`

  * @brief Script : Calculate different words in a `.EAF` file (Parsing an ELAN file)
  * @param Elan input (.eaf)
  * @return List vector with different words according to their frequencies.
  * @run by `python WorldFrequency.py`

#### Head Pose

* `Head_pose_webcam.py`

  * @brief Script : Estimate head pose of a human face.
  * @param Input video.
  * @return Estimated head pose masked as blue with facial output.
  * @run by `python Head_pose_webcam.py`

#### Posture


* `HOG_body.py`

  * @brief Script : Find body pose (example : Standing).
  * @param Input video.
  * @return Estimated body pose masked with green cuboids.
  * @run by `python HOG_body.py`

* `HOG_body_image.py`

  * @brief Script : Find body pose (example : Standing).
  * @param Input video.
  * @return Estimated body pose masked with green cuboids.
  * @run by `python HOG_body_image.py`

#### Scene continuity

* `Scene_Continuity_Foreground.py`

  * @brief Script : Find a change in scene of a news report(can be used more generally).
  * @param Input video.
  * @return Timestamps of scene change (robust).
  * @run by `python Scene_Continuity_Foreground.py`

#### Window size

* `Contours.py`

  * @brief Script : Find contours in real-time videos.
  * @param Input video.
  * @return Contours in video marked as red.
  * @run by `python Contour.py`

* `shapedetection.py`

  * @brief Script : Detect window-like shapes in real-time video.
  * @param Input video.
  * @return Contours in video marked as red, number of window like shapes.
  * @run by `python shapedetection.py`
