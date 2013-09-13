PerchVideoPLayer
PerchSoundObject
PerchRectShape
PerchImage
PerchTextBox
PerchGroup
They will all share some Main Attributes and we will look after the specific ones for each class.

Main attributes – shared among all the objects

<name>perchObjectName </name>
Name of your perchObject

<alignment> PO_ALIGN_TOP_LEFT</alignment>
Set the alignment of your perchObject. The options are:

PO_ALIGN_TOP_LEFT

PO_ALIGN_TOP_CENTER

PO_ALIGN_TOP_RIGHT

PO_ALIGN_CENTER_LEF

PO_ALIGN_CENTER_CENTER

PO_ALIGN_CENTER_RIGHT

PO_ALIGN_BOTTOM_LEFT

PO_ALIGN_BOTTOM_CENTER

PO_ALIGN_BOTTOM_RIGHT

<position>point(640,480,0)</position>
Set the position of your perchObject. Notice how to set the parameters in a vector point() with x,y,z coordinates of your position

<scale>point(0.5,0.5,1)</scale>
Set the scale of your perchObject. Notice how we set the scale through a vector point() that sets the value of the scale in x,y,z coordinates. In this example, our perchObject would be half size

<rotation>-45</rotation>
Set the rotation of your perchObject. The values are float numbers between -360 and 360

<rotationAxis>point(680,285,0)</rotationAxis>
We can rotate objects around a center point(x,y,z) instead of the center of the object

<visible>true</visible>
We can make the object visible or not

<alpha>0.8</alpha>
Set the alpha value for your object. It will be a float between 0 and 1

<offset>point(384,100,0)</offset>
Set the offset position of your perchObject. Notice how to set the parameters in a vector point() with x,y,z coordinates of your offset position

<drawBounds>1</drawBounds>
You can draw the bounds of your perchObject. This takes a “1” for true and a “0” for false

PerchObjects and their specific attributes


PerchVideoPlayer

This video player has the following attributes
file specify the path of where your video is located
loop looks for a string, and you can use “regular”, “none” or “ping-pong”
autoplay specify if you want to put it in autoplay mode with “0” or “1”
So we could have for example:

<videoPlayer file=”media/myVideo.mov” loop=”0” autoplay=”1”>


PerchSoundObject

This audio player has the following attributes
file specify the pah of where your audio is located
loop looks for a string, and you can use “regular”, “none” or “ping-pong”
multiplay specify if your sound can be triggered at the same time by multiple calls with “0” or “1”

So we could have for example:

<soudObject file=”media/mySound.aiff” loop=”0” multiplay=”1”>


PerchRectShape

The PerchRectShape has the following attributes
strokeWidth takes an int
dimension gets a point(x,y,z)
fill_color takes a point with (r,g,b) values
stroke_color takes a point with (r,g,b) values
stroke_width takes an int
fillEnabled takes “0” or “1”
strokeEnabled takes “0” or “1”
useSimpleStroke takes “0” or “1”
closed takes “0” or “1”
fillDrawStyle takes “0” or “1”



PerchImage

The PerchImage is an extension of PerchRectShape so will have the same attributes:
strokeWidth takes an int
dimension gets a point(x,y,z)
fill_color takes a point with (r,g,b) values
stroke_color takes a point with (r,g,b) values
stroke_width takes an int
fillEnabled takes “0” or “1”
strokeEnabled takes “0” or “1”
useSimpleStroke takes “0” or “1”
closed takes “0” or “1”
fillDrawStyle takes “0” or “1”
and to indicate where our image file is located:
file: specify the path

So we could have for example:

<image file=”images/myImage.png” fill_color=”point(255,255,0)” position=”point(640,480,0)”>


PerchTextBox

The PerchTextBox has the following attributes
file specify the path of where your text file is located
text_color takes a point with (r,g,b) values
text_frame takes “0” or “1”
leading takes an int
tracking takes an int
typeface
fontsize
rate takes an int that dictates the rate for reading each line in the file