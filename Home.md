
# **The Door Unlocker Project**

## The Sequence of Operation
<div>
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/good_copt2.gif" width="340" title="Door-Unlocker-Complete-Cycle" alt="Raspberry Pi Door Unlocker with RFID Reader" align="right">
<br>	The Door unlocker is setup so that when a person taps an access card on the RFID reader, the mechanism will unlock the door and allow the person to enter.<br><br>
	To prevent unauthorized personnel from entering, after leaving the door unlocked for 5 seconds, the mechanism will once again trigger, lock the door, and light up the blue LED to indicate that the RFID reader is ready to detect access cards. <br><br><br> <br><br><br><br> <br><br><br> <br><br><br>
</div>

## Materials
<div>
	Pretty much all of the components used here were items purchased from Amazon, and scavenged from the delivery boxes. The only things I did not buy on amazon were the wood to build the stand, the nuts and bolts to fasten them, and the single coat hanger, and some of the tools for wood working. <br><br><br>
</div>

<div>
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rasp-1.jpg" title="Raspberry Pi 3">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Servo-1.jpg" title="Servo Motor Tower Pro MG995">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Batt-1.jpg" title="AA Battery 4pcs + Battery Holder">

<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Rfid-1.jpg" title="MFRC-522 RFID Reader">
<img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/Card-1.jpg" title="RFID Proximity Card">
<img src="https://github.com/hamsterguard/test/blob/master/image/Wire-1.jpg" title="Breadboard Jumper Wires">

<img src="https://github.com/hamsterguard/test/blob/master/image/Led-1.jpg" title="LED 3-6V 3mm Blue">
<img src="https://github.com/hamsterguard/test/blob/master/image/Resist-1.jpg" title="230 ohm Resistor">
<img src="https://github.com/hamsterguard/test/blob/master/image/Power-1.jpg" title="Portable Power Charger (For Testing)">

<img src="https://github.com/hamsterguard/test/blob/master/image/Sticky-1.jpg" title="Command Wall Strips">
<img src="https://github.com/hamsterguard/test/blob/master/image/Material-1.jpg" title="Leftover Wood, Cardboard, and Foamboard">
</div>


## The Build Components

### 1.   [Raspberry Pi](http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/image/Rasp-1.jpg" height="250" title=“RedOutdoorweater” alt=“Our red outdoor sweaters are on sale now!” class="inactiveLink">
  <img src="https://github.com/hamsterguard/test/blob/master/image/Mouse-1.jpg" height="250" >
</div>

This is the main component of the project, and the first item to setup in this build. A basic Raspberry Pi installation is required. You can follow this 
[tutorial by instructables](http://amzn.to/2pM6FQZ) for suggestions on how to set it up, or alternatively, you can purchase a SD Card with the NOOBS OS already [pre-installed](http://amzn.to/2pM6FQZ).<br>
	If your Raspberry Pi does not come with a wireless adaptor module already built in, you can buy an external wireless adaptor here [Amazon](http://amzn.to/2q5fYyb) and set it up by following the instructions [here](http://raspberrypihq.com/how-to-add-wifi-to-the-raspberry-pi/).<br>
	Ensure that your Raspberry Pi is functional before moving on as we will use the raspberry pi to test the next components. For this example, after completing the Raspberry Pi installation setup, we will be accessing the Pi via ssh, and therefore will not need the keyboard, mouse, or monitor. [Here are some instructions for setting up ssh access to your Raspberry Pi](http://bit.ly/2peULxJ). 
	For portability and testing, we used an USB battery charger to power the Raspberry Pi. If this build is expected to be left on for most of the day, we recommend powering the Pi will a wall charger or a [high capacity battery charger] (http://amzn.to/2pfcFAs) around 100 000mah.
	Your Raspberry Pi will look like this, and the notice the empty GPIO pins [Pic] [Pic]


<div>
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%203%20-%20v1.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”>
</div>
