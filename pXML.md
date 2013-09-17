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
<slideshow>
<soundObject>
<pngPlayer>
<video>
<rectangle>
```
###Sensor Classes
```xml
<sensingArea>
<handSensor>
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
<python>
```
###Events
```xml
<event type="onInit">

<!-- triggered by <sensingArea> -->
<event type="onPresent">
<event type="onNotPresent">

<!-- triggered by <handSensor> -->
<event type="onTouch">
<event type="onHover">

<!-- message events either triggere by one of three message actions or by a timer -->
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
     <sensingArea>rect(0,0,200,200)</sensingArea>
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
perchObject (all Object inherit these properties)

_name_ - give it a name

_file_ - specify the path (with ./resources as base URI)

_position_ - Point(x,y,z)

_scale_ - Point(x,y,z)

_dimension_ - Point(x,y,z)

_rotation_ - int

_alpha_ - Point(x,y,z)

_strokeWidth_ - int

_fill_color_ - Point (r,g,b) 

_stroke_color_ - Point (r,g,b) 

_stroke_width_ - int

_fillEnabled_ - boolean

_strokeEnabled_ - boolean
 
* Slideshow

  //Fields

  name - give it a name

  folder - specify the path for the folder with images

  position - Point(x,y,z)

  scale - Point(x,y,z)

  dimension - Point(x,y,z)

  rotation - int

  alpha - Point(x,y,z)

  repeat - boolean // behavior once it arrives to the last slide

  numRepeat - int 

  rate - int // speed for changing slide

 
  //methods

  show()

  hide()


* FFMpeg_Player

  //Fields

  name - give it a name

  file - specify the path

  loop - boolean

  autoplay - boolean

  alpha - Point(x,y,z)


  //methods

  show()

  hide()


* soundObject

  //Fields

  name - give it a name

  file - specify the path

  loop - boolean

  multiplay - boolean

  //methods

  show()

  hide()

 
* pngPlayer
 ```
  