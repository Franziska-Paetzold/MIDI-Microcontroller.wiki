# //first trys: arduino to daw

## Steps

### Test environment

I decided to test with one of the ultrasonic sensors, because they are a major part of the project. The hardware build lokked like this:

<img src="https://user-images.githubusercontent.com/22836416/53301589-ead8dd00-3854-11e9-8c9e-268785566354.png" alt="test build top" width="300"/>
<img src="https://user-images.githubusercontent.com/22836416/53301590-f1675480-3854-11e9-8778-1c125eeb3df8.png" alt="test build front" width="300"/>
<img src="https://user-images.githubusercontent.com/22836416/53301609-2e334b80-3855-11e9-8e41-f3d3f625e3de.png"  alt="serial print out from test buildt" width="600"/>

Please find the code in the subgoals folder.

Before I used the sensors I tested them with the code to make sure that they work correctly.

### Connection 

Back to the roots - more or less. The controller won't be the stand-alone hardware midi controller as expected, but the hardware will control a virtual midi port. In this case it's [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html). The [Hairless MIDI to Serial Bridge](http://projectgus.github.io/hairless-midiserial) is a small program that redirects MIDI signals to and from a serial port. I got the tool hints from [this page](https://www.partsnotincluded.com/midi/how-to-send-receive-messages-over-serial/). After changing the Baud rate to 9600, I got the "Opening MIDI in port #0" message (marked in pink). 

<img src="https://user-images.githubusercontent.com/22836416/53762524-9ecb0f80-3ec8-11e9-962d-5040eb4da492.png"  alt="loop hairless" width="600"/>

___________________________________________________________
#### Didn't work for the ultra sonic sensor, first try:

To connect the serial monitor with Abelton Live, I'm using one out of eleven open source Max-for-Live-tools. The Arduino Max4Live device connects an Arduino Uno to Live using its serial port via USB and allows access to its analog inputs as well as its digital GPIOs. It's based on an Arduino Sketch called StandardFirmata.ino. Please, find the whole m4l-repo [here](https://github.com/Ableton/m4l-connection-kit/tree/master/Arduino). (Firmata is a generic protocol for communicating with microcontrollers from software on a host computer. It is intended to work with any host computer software package.)

After loading the M4L device into Live, I assigned the Arduino (COM4), the I/O pins and mapped a task. 
--> and it didn't work
____________________________________________________________
#### second try 

was another m4l tool, with an ui that I unfortunately didnt understand
____________________________________________________________
#### Didn't work because I don't know how to modify the max part, third try:

To connect the serial monitor with Abelton Live, I'm using a Max-for-Live-tool and I modified the Arduino script. To make it work, I followed a [tutorial](https://ask.audio/articles/diy-motion-sensing-device-controller-for-ableton-live-using-arduino-max) by the DJ Joshua Casper.
The new serial output looks like this, please find the code in the folder ultrasonic_m4l:
<img src="https://user-images.githubusercontent.com/22836416/53699866-f136fe00-3dec-11e9-9eb2-043ddd37651d.png"  alt="serial print out m4l" width="600"/>

To make a communication possible, the Max.API.DeviceParam device will be modified. 

... lost some time in understanding max... and especially in finding the patcher mode icon...
_________________________________________________________________

### DAW

After all the M4L devices failed for me and I've chosen to go with the virtual MIDI port, called testPort at first. In Abletons Live under option > preferences I adapted some settings:

<img src="https://user-images.githubusercontent.com/22836416/53763447-21ed6500-3ecb-11e9-8af8-60ade86f695b.png"  alt="ableton preferences" width="400"/>

So, once more I had to work over the Arduino script. First of all, I installed the [Arduino MIDI library](https://github.com/FortySevenEffects/arduino_midi_library) with the help of Arduino's Library Manager.

--> [documentation](http://fortyseveneffects.github.io/arduino_midi_library/)

--> helpful [video series](https://www.youtube.com/playlist?list=PL4_gPbvyebyH2xfPXePHtx8gK5zPBrVkg)

<img src="https://user-images.githubusercontent.com/22836416/53769077-1ace5300-3edb-11e9-92a8-57bbacd0c46c.png"  alt="midi library" width="600"/>


Then, I tested the example code, please find it under subgoals > 1 > Arduino > midi_test.


## Notes on possible problems for future
- the grove ultrasonic ranger sensors from seed studio need probably an extra adapter
- some times measurement issues (no value) --> find out why 

# Start over

I started over. Again. Because I switched to the interpolation idea, its better to process the data not in the Arduino script, but in a different environment. So, the Arduino script needed to Serial.write() the distance data, and somehow it had to write which sensor triggered that value. So I changed the "indexLetter" from the check script to an index from 1000 to 1004 for each sensor to identify them.
Edit: What was stupid, because Serial.write sends just a single byte, so I gave them the indexes 200-204 and send distances just between 0-100cm. 

Next step is the data processing in Processing. Therefore I added the processing.serial library to the sketch. 

#### Problems
- why is the sensor  A by default always 6?

# final

Start over. No more index letters. No more borders. Arduino sends all data (first the poti value, then the five distance values) with a slash in between. At the and it sends a line break (\n). So it has a good base to be processed in the next script.

The random default values weren't a  problem any longer after building the final case.
