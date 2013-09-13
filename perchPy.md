# perchPy
## Introduction
perchPy is a fully functional Python implementation of the Perch base classes.

## Getting Started

## Reference

                                                                    
                                             
Perch Python API

modul 
		Perch

objects
		Object, PerchObject,
		Point, Color 
		Image, Video, Sound, Slideshow, Textbox, Rectangle,
		Handsensor, Productsensor

modul member functions
		updateImage(Perch.Image , URI)
		updateText(Perch.Textbox, text)
		tween(Perch.PerchObject , tweenDict)

object fields and funtions
	Perch.Object
		//fields
		scale //Perch.Point(sx,sy,sz)
        position //Perch.Point(sx,sy,sz)
        rotation //float rotation
        name //str name
        alpha //float alpha
        visible //bool visible
		//methods
		update()
		draw()
		getParent()
		addChild()
		messageHandler()

	Perch.PerchObject
		//methods
		getChildren()
		init()
		show()
		hide()

	Perch.Point
		//fields
		x
		y
		z
		//methods
		set(x,y,z)

	Perch.Color
		//fields
		r
		g
		b
		a
		//methods
		set(r,g,b,a)

	Perch.Sound
		//fields
		loop //bool
		multiplay //bool
		//methods
		load(URI)
		play()

		
	Perch.Video
		//methods
		load(URI)
		play()
		stop()
		
		
	Perch.Textbox
		//methods
		setup(w,h,pos)
		setBackground(color)
		
		
	Perch.Slideshow
		//methods
		load(URI)
		
		
	Perch.Image
		//methods
		load(URI)
		
	Perch.Handsensor
		//methods
		setup(x,y,w,h)
		messageHandler(msg msg_dict);
		
	Perch.Objectsensor
		setup(x,y,w,h)
		messageHandler(msg msg_dict);