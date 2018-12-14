# 40 in 1 Sensorkit for arduino 

## probably/ could work
### B04 IR Optical Detection / IR Erkennung 
* (-) works with a distance of 8 cm (usual key length is about 14 cm)
* (-) mesuares between 0.5/0.6 V - 2.3 V and an error rate of 0.2 
= 20 Values of 8cm 

* --> with less error rate it could work for Z

* --> with a higher measuring range could be X or Y

### B08 Touch Sensor
could work if it would work

* (-) 4 (a 0.5 cm) per key (2cm), 2 per finger (1cm)

* --> min. 20 values per key needed, 1mm metal stripe possible?

### Ultraschallsensor HC-SR04 
// (5-200 werte auf 20 bis 30 cm)

## maybe/ plan b/ add ons
* B19 Potentiometer / Analog Hall
* B01 Joystick Modul (XY-Achsen)
* B14 Button/Taster

## no 
* B02 5V Relay (elektrischer Schalter) - nothing should happen during an automated loop
* B03 Mikrofon Sensor Modul - no need to detect this kind of pressure
* B05 Flame Sensor - we are not working with fire
* B07/B31 NTC Threshold TTL/ NTC 10k - not working with flames/ fire
* B09 RGB LED - dont need this kind of visual feedback
* B10/B11 Zweifarbige LED 5/3mm
* B15 Tilt Sensor/Neigungssensor - works not before 90 degrees, so its not helpful
* B16 Rotary Encoder / Kodierter Drehschalter  - no need, worse then potentiometer because of no ending
* B20 Temperatur Sensor Modul - not working with temperature
* B21 IR LED / Infrarot LED
* B22 IR Receiver 38KHz / IR Empfanger 38KHz
* B23 Shock Sensor / Schocksensor
* B24 Temperature & Humidity / Temp. & Feuchtigkeit
* B25 1 Watt LED Module 
* B26 Piezo Speaker
* B27 Buzzer
* B28 Flash LED 
* B29 Heartbeat
* B30 Photoresistor / Lichtsensor
* B32 5V Step-engine with driver PCB / Schrittmotor Treiber Board 
* B33 Gas MQ-2
* B34 Voltage Regulator linear
* B35 Voltage Regulator
* B37 8 LED PCB / 8-fach LED PCB
* B38 Temperature I2C / Temperatur I2C Sensor 
* B39 Vibration Sensor / Vibrations Sensor

## don't know
* B06 Hall TTL Sensor - magnets?
* B12/B13 Reed Sensor/Magnet Kontakt Sensor  - magnets? serial feadback doesnt work, visual feedback works
* B18 Light Barrier / Lichtschranke - doesnt work
* B36 Motion Detection / Bewegungsmelder
___________________________________________________________________________________
tested with:
- http://cdn-reichelt.de/documents/datenblatt/A300/4DUINOSENSORKIT.pdf
- http://www.allnet.de





