
# **The Door Unlocker Project**

## The Sequence of Operation
<div>
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/good_copt2.gif" width="340" title="Door-Unlocker-Complete-Cycle" alt="Raspberry Pi Door Unlocker with RFID Reader" align="right">
<br>	The Door unlocker is setup so that when a person taps an access card on the RFID reader, the mechanism will unlock the door and allow the person to enter.<br><br>
	To prevent unauthorized personnel from entering, after leaving the door unlocked for 5 seconds, the mechanism will once again trigger, lock the door, and light up the blue LED to indicate that the RFID reader is ready to detect access cards. <br><br><br> <br><br><br><br> <br><br><br> <br><br><br>
</div>

## Materials
<div>
	Pretty much all of the components used here were items purchased from Amazon, and scavenged from the delivery boxes. The only things I did not buy on amazon were the wood to build the stand, the nuts and bolts to fasten them, and the single coat hanger, and some of the tools for wood working. <br><br>
</div>

<div>
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rasp-1.jpg" title="Raspberry Pi 3">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Servo-1.jpg" title="Servo Motor Tower Pro MG995">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Batt-1.jpg" title="AA Battery 4pcs + Battery Holder">

<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rfid-1.jpg" title="MFRC-522 RFID Reader">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Card-1.jpg" title="RFID Proximity Card">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Wire-1.jpg" title="Breadboard Jumper Wires">

<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Led-1.jpg" title="LED 3-6V 3mm Blue">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Resist-1.jpg" title="230 ohm Resistor">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Power-1.jpg" title="Portable Power Charger (For Testing)">

<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Sticky-1.jpg" title="Command Wall Strips">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Material-1.jpg" title="Leftover Wood, Cardboard, and Foamboard">
</div>


## The Build Components

### 1.   [Raspberry Pi](http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rasp-1.jpg" height="250" title=“RaspberryPi” alt=“Our red outdoor sweaters are on sale now!” class="inactiveLink">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Mouse-1.jpg" height="250" ><br>
</div>

<br>This is the main component of the project, and the first item to setup in this build. A basic Raspberry Pi installation is required. You can follow this 
[tutorial by instructables](http://amzn.to/2pM6FQZ) for suggestions on how to set it up, or alternatively, you can purchase a SD Card with the NOOBS OS already [pre-installed](http://amzn.to/2pM6FQZ).<br><br>
	If your Raspberry Pi does not come with a wireless adaptor module already built in, you can buy an external wireless adaptor here [Amazon](http://amzn.to/2q5fYyb) and set it up by following the instructions [here](http://raspberrypihq.com/how-to-add-wifi-to-the-raspberry-pi/).<br><br>
	Ensure that your Raspberry Pi is functional before moving on as we will use the raspberry pi to test the next components. For this example, after completing the Raspberry Pi installation setup, we will be accessing the Pi via ssh, and therefore will not need the keyboard, mouse, or monitor. [Here are some instructions for setting up ssh access to your Raspberry Pi](http://bit.ly/2peULxJ). <br><br>
	For portability and testing, we used an USB battery charger to power the Raspberry Pi. If this build is expected to be left on for most of the day, we recommend powering the Pi will a wall charger or a [high capacity battery charger](http://amzn.to/2pfcFAs) around 100 000mah.<br><br>


<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%203%20-%20v1.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”><br><br><br><br><br>
</div>

### 2.   [LED](http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Led-1.jpg" height="250" title=“LED” alt=“Read the instructions carefully and you'll never wonder if you were LED astray.” class="inactiveLink">
</div>
<div>
	<br>The LED will be used here as an indicator to let you know when the RFID reader is active and ready to read. See this tutorial on testing the LED on the Raspberry Pi. Connect the LED and a 110ohm resistor, in shown the arrangement below. <br><br>
</div>

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/LED_plug-1.jpg" height="250" title=“RaspberryPi” alt=“Our red outdoor sweaters are on sale now!” class="inactiveLink">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/LED_plug-2.jpg" height="250" ><br><br>
</div>

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%20Plugged%20-%20LED.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”><br><br><br><br><br>
</div>

### 3. [RFID Reader] (http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rfid-1.jpg" height="250" title=“RFID Reader” alt=“TIL that my delivered RFID was DOA and IMHO a POS FML #NBD.” class="inactiveLink">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rfid_plug-1.jpg" height="250">
</div>
<div>
		<br>The RFID Reader will be there to detect access cards or fobs and trigger the mechanism. See the instructions to use the RFID Reader. <br><br>
	You will need to also enter the following into the terminal:
</div>

		$ cd .. .. 
		$ nano /boot/config.txt
                    (add the lines to the bottom : device_tree_param=spi=on
                                                   dtoverlay=spi-bcm2708
		$ sudo apt-get install python-dev
		$ git clone https://github.com/lthiery/SPI-Py.git
		$ cd SPI-Py
		$ git clone https://github.com/mxgxw/MFRC522-python.git 
		$ sudo apt-get update
		$ sudo apt-get upgrade
		$ sudo rpi-update
		$ cd MFRC522-python
		$ sudo python Read.py

<div>
	<br>Connect the RFID Reader to the Raspberry Pi in the arrangement shown.<br><br>
</div>

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%20Plugged%20-%20RFID.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”><br><br><br><br><br>
</div>

### 4. [Servo Motor](http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Servo-1.jpg" height="250" title=“Servo” alt=“I first suspected that they were Robots posing as Mexican Police officers when I noticed that their badges had the motto 'To Servo and Protecto'.” class="inactiveLink">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Servo_plug-1.jpg" height="250">

</div>
	<br>The two servo motors are here to move the Unlocker arm and the lock gripper. See this tutorial as an example of how to use your servo motor. For this example build, we will be using the pigpiod library to manage the two servo motors. See installation instructions for pigpiod(http://abyz.co.uk/rpi/pigpio/download.html).<br><br>
	Connect the motors with the additional battery pack to the Raspberry Pi. The battery pack is to provide power to the servo motor so that the servo motors don't impose too large a drain on the Pi. <br><br>
	For flexibility of testing and ease of labelling, I added extra wires to extend the reach of the servo, but this is optional. If you do choose to buy additional cables, you can link up all of the Ground GPIO pins to provide a central point to access.<br><br>
<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%20Plugged%20-%20Servo.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”><br><br><br><br><br>
</div>

### 5.  Stand and Gripper

<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Setup1.jpg" height="250" title=“RaspberryPi” alt=“Our red outdoor sweaters are on sale now!” class="inactiveLink">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Gripper1.jpg" height="250" ><br>
</div>

<div>
	<br>Depending on your experience with building, the stand may be the most challenging to assemble as it would depend on the door you intend to attach it to. Mine has been modelled specifically according to the shape of my office door.<br><br>
	It primarily comprises of 3 portions, the Backboard, the Offsetter, the Hinge, the Swivel arm, the Gripper. The Backboard is made of cardboard, 2 layers, behind it, command adhesives were applied to stick it to the door. <br><br>
The Offsetter are pieces of wood that raise the servo motor and Hinge off away from the backboard to match the protruding depth of the deadbolt handle. My set was put assembled from leftover wood and cardboard with measurements that sport very amenable and high tolerances.<br><br>
	The top servo motor pivots the arm over a regular 2" door hinge. The bolts, screws, and other fasteners were bought from a dollar-store. They are not expected to carry much weight unless you place additions to the arm. Zipties were also used to fasten the servo motors to the wooden pieces.<br><br>
	The twisting Gripper was fashioned from about 3 thin layers of foam board, held in place with a cardboard and secured to the servo arm with screws. The idea is to stack enough layers of foam board so as to cover as much of the deadbolt lock handle when it makes contact to open or close the lock.<br>
</div>
<br><br><br><br><br>

### 6.  Python Files

<div>
	<br>Add the relevant Shell and Python Files to the home folder:<br>
</div>

             Run_unlocker.sh
             Unlocker.py
             MFRC522.py
             New_Read.py
             New_Write.py

<div>
        Run 'python New_Write.py' and tap a fob you wish to register. <br><br>
        (NOTE: EXISTING DATA WILL BE OVERWRITTEN).<br><br>
	Connect all components to the Raspbery Pi<br><br>
        Run 'sh Run_unlocker.sh' from the terminal and begin<br><br>
</div>
