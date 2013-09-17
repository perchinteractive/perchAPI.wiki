### Background image
```xml
    <image name="background">
        <file>images/background.jpg</file>
        <position>Point(640,400,0)</position>
    </image>
```

### Background image and product that reveals an image

#### template file: 
```xml
    <class name="product_toggle">
		<perchObject>
			<name input="product_name">product_name</name>
			<position input="productPos">Point(640,400,0)</position>
			<content>
                                //spotlight image to highlight the product
				<image name="spotlight">
					<file>images/spotlight.png</file>
				</image>
                                //pick up sign to guide the user in the interaction
				<image name="pickmeup">
					<file>images/pickmeup.png</file>
					<position>Point(-100,180,0)</position>
                                </image>
                                //image that will appear once the user removes the product
                                <image name="imageProduct">
					<file>images/product.png</file>
                                </image>
                                //sound triggered once the user removes the product
				<soundObject name="pickupSound" loop="0" multiplay="1">
					<file input="audio_file_name">sounds/pickupsound.aif</file>
				</soundObject>
                
				<sensingArea input="objectSenseRect">rect(0,0,120,120)</sensingArea>
                
			</content>
            
			<event type="onInit">
				<show>spotlight</show>
                                <show> pickmeup</show>
                                <hide>pickUpSound</hide>
                                <hide>imageProduct</hide>
                        </event>
            
			<event type="onPresent">
				<show>spotlight</show>
                                <show> pickmeup</show>
                                <hide>pickUpSound</hide>
                                <hide>imageProduct</hide>
                        </event>
            
			<event type="onNotPresent">
				<hide>spotlight</hide>
                                <hide> pickmeup</hide>
                                <show>pickUpSound</show>
                                <show>imageProduct</show>
			</event>
            
		</perchObject>
	</class>
```
#### layout file:

    <image name="background">
        <file>images/background.png</file>
        <position>Point(640,400,0)</position>
    </image>
    
    <instance class = "product_toggle">
        <name input="product_name">product1</name>
        <position input="product_position">Point(640,400,0)</position>
    </instance>
    

