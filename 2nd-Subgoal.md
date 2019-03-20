## Software update:
Beside the ultrasonic_xxx.ino scripts, that test just one of the sensor types, I also wrote the check_all_sensors script. This should be run before everything gets started to check if the connection between works correctly.

Both types of ultrasonic sensor work a little differently in hardware and software. For example, the Groove one doesn't need to have the nc/trigger connected. Furthermore, it needs to download(!) an include the ultrasonic library.  
<img src="https://user-images.githubusercontent.com/22836416/54675594-25a1fe00-4aff-11e9-8f07-b048af5dfcca.png" alt="grove ultrasonic library " width="300"/>

To do the check, I would recommend putting the controller behind a laptop screen or something similar...

<img src="https://user-images.githubusercontent.com/22836416/54675596-25a1fe00-4aff-11e9-8d43-98f64b3ff7b0.jpeg" alt="controller behind laptop to do sensor_check " width="300"/>

...and then to run the script. The output in the serial monitor should look something like this:
<img src="https://user-images.githubusercontent.com/22836416/54675595-25a1fe00-4aff-11e9-94fc-79b51beb87c1.png" alt="sensor_check output " width="600"/>

## Hardware Update:

To solve the adapter problem with the grove sensor, mentioned in subgoal 1, I just cut it off and added wires.

<img src="https://user-images.githubusercontent.com/22836416/54677158-a1517a00-4b02-11e9-9042-bf4a76b72b84.jpeg" alt="wiring" width="200"/>

Because of the Grove ultrasonic implementation, I could get rid of the white nc/trigger cable for the two Grove sensors.