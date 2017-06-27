## Short Brief about Computer Vision & OpenCV

### CV
  Computer vision is an interdisciplinary field that deals with how computers can be made for gaining high-level understanding from digital images or videos. From the perspective of engineering, it seeks to automate tasks that the human visual system can do.
  
  Computer vision is concerned with the automatic extraction, analysis and understanding of useful information from a single image or a sequence of images. It involves the development of a theoretical and algorithmic basis to achieve automatic visual understanding. As a scientific discipline, computer vision is concerned with the theory behind artificial systems that extract information from images. The image data can take many forms, such as video sequences, views from multiple cameras, or multi-dimensional data from a medical scanner. As a technological discipline, computer vision seeks to apply its theories and models for the construction of computer vision systems.
  

### [OpenCV](http://docs.opencv.org/2.4/index.html)
  OpenCV is an Image Processing library created by Intel and maintained by Willow Garage. It's available for C, C++, and Python and several creative programming languages. (ex. Processing, Max/Msp/Jitter, C++ base - Openframeworks & Cinder ... etc.), It's an open-source library and easy to use and many good resources. 



## OpenCV face-detection and object tracking

<h3>Goal </h3>
<p>In this session,</p>
<ul>
<li>We will see the basics of face detection using Haar Feature-based Cascade Classifiers</li>
<li>We will extend the same for eye detection etc.</li>
</ul>
<h3>Basics </h3>
<p>Object Detection using Haar feature-based cascade classifiers is an effective object detection method proposed by Paul Viola and Michael Jones in their paper, "Rapid Object Detection using a
Boosted Cascade of Simple Features" in 2001. It is a machine learning based approach where a cascade function is trained from a lot of positive and negative images. It is then used to detect objects in other images.</p>
<p>Here we will work with face detection. Initially, the algorithm needs a lot of positive images (images of faces) and negative images (images without faces) to train the classifier. Then we need to extract features from it. For this, haar features shown in below image are used. They are just like our convolutional kernel. Each feature is a single value obtained by subtracting sum of pixels under white rectangle from sum of pixels under black rectangle.</p>

![](http://docs.opencv.org/trunk/haar_features.jpg)

<p> Now all possible sizes and locations of each kernel is used to calculate plenty of features. (Just imagine how much computation it needs? Even a 24x24 window results over 160000 features). For each feature calculation, we need to find sum of pixels under white and black rectangles. To solve this, they introduced the integral images. It simplifies calculation of sum of pixels, how large may be the number of pixels, to an operation involving just four pixels. Nice, isn't it? It makes things super-fast.</p>
<p>But among all these features we calculated, most of them are irrelevant. For example, consider the image below. Top row shows two good features. The first feature selected seems to focus on the property that the region of the eyes is often darker than the region of the nose and cheeks. The second feature selected relies on the property that the eyes are darker than the bridge of the nose. But the same windows applying on cheeks or any other place is irrelevant. So how do we select the best features out of 160000+ features? It is achieved by <b>Adaboost</b>.</p>

![](http://docs.opencv.org/trunk/haar.png)

<p> For this, we apply each and every feature on all the training images. For each feature, it finds the best threshold which will classify the faces to positive and negative. But obviously, there will be errors or misclassifications. We select the features with minimum error rate, which means they are the features that best classifies the face and non-face images. (The process is not as simple as this. Each image is given an equal weight in the beginning. After each classification, weights of misclassified images are increased. Then again same process is done. New error rates are calculated. Also new weights. The process is continued until required accuracy or error rate is achieved or required number of features are found).</p>
<p>Final classifier is a weighted sum of these weak classifiers. It is called weak because it alone can't classify the image, but together with others forms a strong classifier. The paper says even 200 features provide detection with 95% accuracy. Their final setup had around 6000 features. (Imagine a reduction from 160000+ features to 6000 features. That is a big gain).</p>
<p>So now you take an image. Take each 24x24 window. Apply 6000 features to it. Check if it is face or not. Wow.. Wow.. Isn't it a little inefficient and time consuming? Yes, it is. Authors have a good solution for that.</p>
<p>In an image, most of the image region is non-face region. So it is a better idea to have a simple method to check if a window is not a face region. If it is not, discard it in a single shot. Don't process it again. Instead focus on region where there can be a face. This way, we can find more time to check a possible face region.</p>
<p>For this they introduced the concept of <b>Cascade of Classifiers</b>. Instead of applying all the 6000 features on a window, group the features into different stages of classifiers and apply one-by-one. (Normally first few stages will contain very less number of features). If a window fails the first stage, discard it. We don't consider remaining features on it. If it passes, apply the second stage of features and continue the process. The window which passes all stages is a face region. How is the plan !!!</p>
<p>Authors' detector had 6000+ features with 38 stages with 1, 10, 25, 25 and 50 features in first five stages. (Two features in the above image is actually obtained as the best two features from Adaboost). According to authors, on an average, 10 features out of 6000+ are evaluated per sub-window.</p>
<p>So this is a simple intuitive explanation of how Viola-Jones face detection works. Read paper for more details or check out the references in Additional Resources section.</p>
<h3>Haar-cascade Detection in OpenCV </h3>
<p>OpenCV comes with a trainer as well as detector. If you want to train your own classifier for any object like car, planes etc. you can use OpenCV to create one. Its full details are given here: <a class="el" href="../../dc/d88/tutorial_traincascade.html">Cascade Classifier Training</a>.</p><p>Here we will deal with detection. OpenCV already contains many pre-trained classifiers for face, eyes, smile etc. Those XML files are stored in opencv/data/haarcascades/ folder. Let's create face and eye detector with OpenCV.</p><p>First we need to load the required XML classifiers. Then load our input image (or video) in grayscale mode. </p>

```python
import numpy as np
import cv2
face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
eye_cascade = cv2.CascadeClassifier('haarcascade_eye.xml')
img = cv2.imread('sachin.jpg')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
```
<p> Now we find the faces in the image. If faces are found, it returns the positions of detected faces as Rect(x,y,w,h). Once we get these locations, we can create a ROI for the face and apply eye detection on this ROI (since eyes are always on the face !!! ). </p>

```python
faces = face_cascade.detectMultiScale(gray, 1.3, 5)
for (x,y,w,h) in faces:
    cv2.rectangle(img,(x,y),(x+w,y+h),(255,0,0),2)
    roi_gray = gray[y:y+h, x:x+w]
    roi_color = img[y:y+h, x:x+w]
    eyes = eye_cascade.detectMultiScale(roi_gray)
    for (ex,ey,ew,eh) in eyes:
        cv2.rectangle(roi_color,(ex,ey),(ex+ew,ey+eh),(0,255,0),2)
cv2.imshow('img',img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

<p> Result looks like below:</p>

![](http://docs.opencv.org/trunk/face.jpg)
![](https://i.ytimg.com/vi/eLrNVppByAU/hqdefault.jpg)


 <h3>Additional Resources </h3>
<ol type="1">
<li>Video Lecture on <a href="http://www.youtube.com/watch?v=WfdYYNamHZ8">Face Detection and Tracking</a></li>
<li>An interesting interview regarding Face Detection by <a href="http://www.makematics.com/research/viola-jones/">Adam Harvey</a></li>
</ol>

**The article above is refereed from OpenCV official Documents.**

## implement FaceTracker with Tilt and Pan Camera with arduino

**By python 2 with arduino**

python code : [here](https://github.com/skyrockprojects/summer-program-2017/blob/master/Face2Face/proto.py)

arduino code : [here](https://github.com/skyrockprojects/summer-program-2017/blob/master/Face2Face/f2f.ino)

Description:

```python

#import library
import cv2, sys, time

#init & define 
cascPath = "haarcascade_frontalface_default.xml"
faceCascade = cv2.CascadeClassifier(cascPath)
video_capture = cv2.VideoCapture(0)

while True:
    # Capture frame-by-frame
    ret, frame = video_capture.read()

    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    faces = faceCascade.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=10,
        minSize=(30, 30),
        flags=cv2.cv.CV_HAAR_SCALE_IMAGE
    )

    # Display the resulting frame
    cv2.imshow('Video', frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# When everything is done, release the capture
video_capture.release()
cv2.destroyAllWindows()
```

import cv2  library for using cv2 functions, 
and to capture a video, you need to create a VideoCapture object. Its argument can be either the device index or the name of a video file. Device index is just the number to specify which camera. Normally one camera will be connected (as in my case). So I simply pass 0 (or -1). You can select the second camera by passing 1 and so on. After that, you can capture frame-by-frame. But at the end, **don't forget to release the capture. **

ret --- haven't found good description yet...

**_reference_**
cv2 [cascadeclassifier](http://docs.opencv.org/2.4/modules/objdetect/doc/cascade_classification.html?highlight=cascadeclassifier) class
cv2 [cvtColor](http://docs.opencv.org/2.4/modules/imgproc/doc/miscellaneous_transformations.html?highlight=cvtcolor#cv2.cvtColor)

**Draw a rectangle on face**

```python
# Draw a rectangle around the faces
    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 0), 2)
        
        # Get the center of the face
        face_center_x = x + w/2
        face_center_y = y + h/2
        #print(face_center_x, face_center_y)

        FRAME_W = video_capture.get(cv2.cv.CV_CAP_PROP_FRAME_WIDTH)
        FRAME_H = video_capture.get(cv2.cv.CV_CAP_PROP_FRAME_HEIGHT)

        # Correct relative to center of image
        turn_x  = float(face_center_x - (FRAME_W/2))
        turn_y  = float(face_center_y - (FRAME_H/2))

        #print(turn_x, turn_y)

        # Convert to percentage offset
        turn_x  /= float(FRAME_W/2)
        turn_y  /= float(FRAME_H/2) 
        
        #print(turn_x, turn_y)
        print ("x: %.2f y:%.2f" % (turn_x, turn_y)) 
```

In this case, we use cv2.rectangle function to draw. In computer graphic programming, we have several type of way to sort x & y coordination. Let's talk about it a bit!

**Pixels and Coordinates**

A computer screen is the ultimate playground of graphics. So, to begin with, we must first understand the coordinate system, which is a scheme for identifying every point on the screen. Painting a graphic symbol on the computer screen starts with the minuscule element called pixel (picture element), so a symbol or an image is nothing but a pattern of pixels in art form. In a simple terms, a pixel is a coincidental point of intersecting reference lines of a coordinate system when the computer screen is imagined as a simple sheet of graph paper.


* The Cartesian coordinate system

![](http://www.developer.com/imagesvr_ce/2702/Graphics1.png)


* Default coordinate system of computer screen. Units measured in pixels

![](http://www.developer.com/imagesvr_ce/989/Graphics2.png)


**Display Intricacies**

Pixels drawn on the computer screen are mapped to an array of contiguous memory locations that hold the color of each pixel. At the simplest level, there is one memory bit for each pixel. Because memory bits have only two states (0 or 1), a single bit plane can produce only two colors, black or white. A modern display system uses multiple-bit planes for a single color value. For example, a 24-bit plane is grouped into 8 bits of a 3-bit plane. Each group can produce 28=256 shades of a single color, say red. Therefore, if we combine green and blue as well, we get a combination of (28)3=224=16,777,216 possible colors. Another display intricacy is the refresh rate of a computer screen. The refresh rate is the screen repaint job per time frame. For a continuous, flicker-less display, the minimum refresh rate required is 24 frames/second; in other words, the display should be repainted at least 24 times in a second to create an illusion of continuous image. 24 is the standard, magic number, to cheat our optic nerves into believing something is on always while in actuality it is continuously on and off. For example, if a light tied to a string is rotated very fast, you will create an optical illusion of a circle.

![](http://www.kdnuggets.com/wp-content/uploads/vision-grey-square.jpg)

### Simple math to help us to do re-correction: 


***


**Get the center of the face**

_new_x  = old_x + width/2_

_new_y  = old_y + height/2_

**Correct relative to center of image**

_new_x  = old_x - (FRAME_Width/2)_

_new_y  = old_y - (FRAME_Height/2)_


**Convert to percentage offset**

_percent_x  /= FRAME_W/2_

_percent_y  /= FRAME_H/2_



***


Then we are good to go to next step ---> use new x, y coordination to control servo motors with PAN & TILT fashion. 








...... to be continued.

### Send or receive your data <-> other softwares or devices

**Open Sound Control protocol(OSC)**
  
Max/Msp code : [here](https://github.com/skyrockprojects/summer-program-2017/blob/master/Face2Face/maxmsp_demo/osc%26serialport.maxpat)

OSC (Open Sound Control), ArtNet, DMX, MIDI and few other protocols are often used and applied in many multimedia/ interactive/performance/art projects. @Skyrockprojects we are going to play with OSC first, which has wide range of data types and capacity. 

In this demo code, we simply use **udpreceive** object to get x and y value from our previous python OpenCV script. 

![](https://raw.githubusercontent.com/skyrockprojects/summer-program-2017/master/Face2Face/maxmsp_demo/Screen%20Shot%202017-06-27%20at%2017.14.15.png)





**Wifi ESP 8266 module**

Description:

Coming soon.

**Basic serial communication**  

Description:

Coming soon.

**Socket IO via internet**

Description:

Coming soon.


## Tilt & Pan Camera OpenCV by OpenMV

[OpenMV](https://github.com/openmv/openmv)

OpenMv is a module which build with camera, and it's ready to use with MicroPython. OpenMV cameras are programmable in Python3 and come with an extensive set of image processing functions such as face detection and tracking, keypoints descriptor, color blobs tracking, QR and Bar codes support, AprilTags, GIF and MJPEG recording and much more.

You can find the sample code: [here](https://github.com/skyrockprojects/summer-program-2017/blob/master/Face2Face/FacePanTilt_openmv.py)

**Implement with Wifi sheild:**

Coming soon.

## Tilt & Pan Camera OpenCV by RaspberryPi with PiCam