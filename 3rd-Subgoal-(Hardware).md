This subgoal includes the prework and the [sensor tests](https://github.com/Franziska-Paetzold/Orientierungsprojekt/wiki/Sensor-Testing-List). 

- just ultrasonic

- rest not present/work for 2axises can be done just by the ultrasonics --> less hardware = cheaper

## case prototype progress:
### wiring

To get rid of the cable spaghetti:

<img src="https://user-images.githubusercontent.com/22836416/54677162-a1ea1080-4b02-11e9-9202-e7543081dd56.jpeg" width="200"/>

I unplugged everything and started over connecting everything. This time I used some "color codes" and stuck some cables usefully with some tape together.  I stuck the bonds between two cables, too, to make the whole construction more resistant. 

#### color codes
- VCC/+/5V - red/orange 
- GND - black/brown (purple from breadboard to arduino)
- echo/sig - yellow/green
- trigger - white/grey

I used the secondly named color as soon as I got rid of the first one.

#### sticking

I stuck the three to four cables at one sensor together. After the wire extension, I stuck volt and ground together, because they go to the breadboard and I stuck the cables together, that go to the pins, because they go in my case directly to the Arduino.

<img src="https://user-images.githubusercontent.com/22836416/54677165-a1ea1080-4b02-11e9-873b-891c276b96fa.jpeg" alt="wiring" width="200"/>

### case prototype 

I started working with sticking the sensors to the desk.

<img src="https://user-images.githubusercontent.com/22836416/54677163-a1ea1080-4b02-11e9-99c4-af0045736055.jpeg" alt="wiring" width="300"/>

To make it portable, I stuck all sensors to a piece of cardboard, that I stuck to the desk. 

<img src="https://user-images.githubusercontent.com/22836416/54677164-a1ea1080-4b02-11e9-9547-2e6943acd5df.jpeg" alt="wiring" width="300"/>

To make it a serious controller I started crafting a case for the sensors. I did a lot of measuring and it turned out, that the different types of sensor have necessary measurement differences. Furthermore, I did some tests to get the right angle to work with it by sitting in front of the controller on a desk. The prototypical result looked like this:

<img src="https://user-images.githubusercontent.com/22836416/54640400-fa33fa80-4a8f-11e9-9a74-b182ccf822b6.jpeg" alt="cardboard prototype" width="300"/>
<img src="https://user-images.githubusercontent.com/22836416/54640410-fb652780-4a8f-11e9-9593-6cf90c9e69cb.jpeg" alt="cardboard prototype" width="300"/>

#### crafting progress:
<img src="https://user-images.githubusercontent.com/22836416/54640401-fa33fa80-4a8f-11e9-861a-be479ba0ac00.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640403-fa33fa80-4a8f-11e9-9fb5-08cee452d865.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640405-facc9100-4a8f-11e9-807d-b8f8d3e085b6.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640406-facc9100-4a8f-11e9-9ce1-7b1ee07ad4fa.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640407-facc9100-4a8f-11e9-884d-d921c2cc313e.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640408-facc9100-4a8f-11e9-9ea6-4b99fea5b618.jpeg" alt="crafting progress" width="200"/>
<img src="https://user-images.githubusercontent.com/22836416/54640409-fb652780-4a8f-11e9-895c-33e72459fac8.jpeg" alt="crafting progress" width="200"/>

### extension

Failed to add a crazy push potentiometer, but added a normal potentiometer. Failed after a few days the make the LCD display work. So the current mode is just readable in the processing script. 

# final case
<img src="https://user-images.githubusercontent.com/22836416/55934653-8e2d5800-5c31-11e9-90b3-31508b09e88a.jpeg" alt="final case" width="400"/>

I removed the angle because it felt hard to play for multiple people while testing the prototype. Now the breadboard and the arduino are in the case included too. So the the whole construction is less prone to error. For usabilty reasons I also draw the "keys" for the accord, so the user know easier how to play. 
 