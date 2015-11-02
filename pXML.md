##Introduction
pXML is the main interface to create interactive perch objects (perchObjects). It supports rich media (i.e. images, videos, audiofiles, stop motions, image slideshow
##Quick Start
Navigate to the resources folder your perch application is located in and open the *-layout.xml  

##pXML tags and objects
###Base Class
```xml
<perchObject>
```
###Media Classes
```xml
<image>
<perchMetaObject>
<soundObject>
<video>
<videoItem>
<particles>
```
###Sensor Classes
```xml
<volumeTrackingArea>
<handTrackingArea>
```
###Timer
```xml
<timer>
```
###Action Methods
```xml
<show>
<hide>
<tell_message>
<broadcast_message>
<bubble_message>
```
###Events
```xml
<event type="onInit">
<event type="onIdle">

<!-- triggered by <volumeTrackingArea> -->
<event type="onPresent">
<event type="onNotPresent">

<!-- triggered by <handTrackingArea> -->
<event type="onTouchPress">
<event type="onTouchEnter">
<event type="onTouchLeave">

<!-- message events either triggered by one of three message actions or by a timer -->
<event type="onMessage" message="msg" name="obj_sender">
```
###Object in use
A simple image:
```xml
inline:
<image file="myImage.png" name="img" />
or expanded:
<image>
  <name>img</name>
  <file>myImage.png</file>
  <position>Point(200,200,0)</position>
</image>
```

A simple perchObject
```xml
<perchObject>
  <name>myObj</name>
  <content>
     <image name="one" file="myImg1.png" />
     <image name="two" file="myImg2.png" />
     <soundObject loop="0">
        <file>mySound.wav</file>
     </soundObject>
     <volumeTrackingArea>rect(0,0,200,200)</volumeTrackingArea>
  </content>
  <event type="onInit">
     <show>one</show>
     <hide>two</hide>
  </event>
  <event type="onPresent">
    <hide>one</hide>
    <show>two</show>
  </event>
  <event type="onNotPresent">
    <show>one</show>
    <hide>two</hide>
    <show>mySound</show>
  </event>
</perchObject>
```

###Object properties
**perchObject** (all Objects inherit these properties)
```xml
<name>name</name>
<position>Point(x,y,z)</position>
<scale>Point(x,y,z)</scale>
<dimension>Point(w,h,0)</dimension>
<rotation>0-360</rotation>
<alpha>0.0-1.0</alpha>
<fillEnabled>0/1</fillEnabled>
<fill_color>rgb(r,g,b)</fill_color>
<strokeEnabled>0/1</strokeEnabled>
<stroke_color>rgb(r,g,b)</stroke_color>
<strokeWidth>int</strokeWidth>
<show alpha="1" duration="2" repeat="none" function="sinusInFunc" />
<hide alpha="0" duration="2" repeat="none" function="sinusInFunc" />
```
**image**
```xml
<file>PATH/TO/IMAGE.png</file>
```
**slideshow**
```xml
<folder type="images">PATH/TO/FOLDER</folder>
<repeat>regular/none/pingpong</repeat>
<numRepeat>int</numRepeat>
<rate>float</rate> -- speed of slide switching in seconds
<delay>float</delay>
<tweenIn scale="Point(1,1,1)" duration="2" repeat="none" function="sinusInFunc" /> //define transition behavior
<tweenOut scale="Point(.01,1,1)" duration="1" repeat="none" function="sinusInFunc" /> //define transition behavior
```
**video**
```xml
<file>URI/TO/VIDEO.mov</file>
<loop>0/1</loop>
<autoplay>0/1</autoplay>
```
**soundObject**
```xml
<file>URI/TO/SOUND.mp3</file>
<loop>0/1</loop>
<multiplay>0/1</multiplay>
```
**pngPlayer**
```xml
<folder type="images">URI/TO/IMAGES</file>
<loop>0/1</loop>
<rate>int</rate>
```


  