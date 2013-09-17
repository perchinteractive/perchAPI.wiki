### Background image
<root>
    
    <image name="background">
        <file>images/background.jpg</file>
        <position>Point(640,400,0)</position>
    </image>
    
</root>


### Background image and product that reveals an image

### templates file: 

<root>
    <class name="product_toggle">
		<perchObject>
			<name input="product_name">product_name</name>
			<position input="productPos">Point(640,400,0)</position>
			<content>
                
				<image name="spotlight">
					<file>images/spotlight.png</file>
				</image>
                
				<image name="pickmeup">
					<file>images/pickmeup.png</file>
					<position>Point(0,180,0)</position>
                                </image>
                
                                <image name="imageProduct">
					<file>images/product.png</file>
                                </image>
                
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
</root>	

### layout file:

<root>
    
    <image name="background">
        <file>images/background.png</file>
        <position>Point(640,400,0)</position>
    </image>
    
    <instance class = "product_toggle">
        <name input="product_name">product1</name>
        <position input="product_position">Point(640,400,0)</position>
    </instance>
    
</root>	







