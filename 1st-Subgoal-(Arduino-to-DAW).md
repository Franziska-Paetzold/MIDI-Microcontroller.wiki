# Arduino to DAW

## Steps

<img src="https://user-images.githubusercontent.com/22836416/53301589-ead8dd00-3854-11e9-8c9e-268785566354.png" alt="test build top" width="300"/>
<img src="https://user-images.githubusercontent.com/22836416/53301590-f1675480-3854-11e9-8778-1c125eeb3df8.png" alt="test build front" width="300"/>
<img src="https://user-images.githubusercontent.com/22836416/53301609-2e334b80-3855-11e9-8e41-f3d3f625e3de.png"  alt="serial print out from test buildt" width="600"/>

## Explanations

The ultraonic sensor emits an ultrasound at 40 000 Hz which travels through the air and if there is an object or obstacle on its path It will bounce back to the module. Considering the travel time and the speed of the sound you can calculate the distance. Find more on that and the distance calculation [here](https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/).

<img src="https://howtomechatronics.com/wp-content/uploads/2015/07/Ultrasonic-Sensor-Diagram.png" alt="Ultrasonic sensor diagram" width="600"/>
<img src="https://howtomechatronics.com/wp-content/uploads/2015/07/Ultrasonic-Sensor-Equasions.png" alt="Ultrasonic sensor equasions" width="600"/>

[source](https://howtomechatronics.com)

## Notes on possible problems for future
- the grove ultrasocnic ranger sensors from seed studio need probably an extra adapter
- some times measurement issues (no value) --> find out why 

