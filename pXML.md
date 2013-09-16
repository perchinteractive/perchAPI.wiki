These are the Perch Objects available:

* Image, Slideshow, FFMpeg_Player, SoundObject, pngPlayer, TextBox

and the list of their fields and methods

* Image

 //Fields

 name - give it a name

  file - specify the path

  position - Point(x,y,z)

  scale - Point(x,y,z)

  dimension - Point(x,y,z)

  rotation - int

  alpha - Point(x,y,z)

  strokeWidth - int

  fill_color - Point (r,g,b) 

  stroke_color - Point (r,g,b) 

  stroke_width - int

  fillEnabled - boolean

  strokeEnabled - boolean
 
  //methods

  show()

  hide()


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

  

  
