To measure the screen brightness as a function of position, we construct a grid that installs in place of the vat, dividing the screen into 66 10mm x 10mm sectors, and a holder for a light-dependent resistor (LDR) that fits into each grid position. This allows you to make an accurate map of your screen illumination that can hopefully later be converted into a mask to level the brightness. 

* Make the [grid and LDR holder at Thingiverse](https://www.thingiverse.com/thing:3728374).  Also included are two .photon files that illuminate the entire screen for 11x 30-second intervals, allowing you adequate time to make all the measurements. One is all-white (LCD off) and one is all-black (LCD fully on).

![HolderSTL](https://user-images.githubusercontent.com/52144433/60999675-5a8dc700-a321-11e9-967a-efdb2b348029.jpg)
![GridSTL](https://user-images.githubusercontent.com/52144433/60999684-611c3e80-a321-11e9-8a70-29b7efc8152f.jpg)

* Get a light-dependent resistor (LDR) and an Arduino Uno board to build this simple Arduino circuit:

![Arduino LDR Circuit](https://user-images.githubusercontent.com/11083514/60633244-a90f0300-9e01-11e9-833f-33e856c5bd23.png)

* Install your LDR into the holder.  Fix it in place with a drop of adhesive behind the sensor, and wire everything up to your Uno.

![LDR1](https://user-images.githubusercontent.com/52144433/60999353-96745c80-a320-11e9-9b0d-2c4c056b6b67.jpg)
![LDR2](https://user-images.githubusercontent.com/52144433/60999354-96745c80-a320-11e9-9202-ada9cce72bfc.jpg)
![UnoLDRMeter](https://user-images.githubusercontent.com/52144433/60999348-96745c80-a320-11e9-916a-c52e995ceb5e.jpg)

* Download the [Lightmapping Arduino Sketch](/Photonsters/MaskMappingTools/tree/master/light-meter-LDR-ArduinoSketch), and install it to your Uno using the [Arduino IDE](https://www.arduino.cc/en/main/software).

* Download one of the binary [Lightmapping Grid Sketches](https://github.com/Photonsters/MaskMappingTools) for your platform (or get the source folder and the [Processing IDE](https://processing.org/download/)).  With the Arduino project connected to your PC, start the Processing sketch.  If the Arduino is properly communicating with the app through the Arduino serial interface, you will see a grid of values that changes with varying light exposure atthe LDR.

![ProcessingSketch](https://user-images.githubusercontent.com/52144433/60999355-96745c80-a320-11e9-9521-eefb5a15f340.png)

* Download and print the .photon files [at Thingiverse](https://www.thingiverse.com/thing:3728374). When the screen is illuminated, move the LDR sensor to each position of the grid, wait for the value to settle down (about 1.5 seconds) and then click the grid position in the light mapping tool that corresponds to the position your LDR is currently measuring, to lock the value into the app.  Continue this until you have measured all the positions, and have all cells showing green in the app.

![Grid](https://user-images.githubusercontent.com/52144433/60999352-96745c80-a320-11e9-821d-7464e10ec7d1.jpg)

* Once you are finished, save the table as a .csv file for further analysis in excel, or other tools.  Here are some example measurements displayed as surface plots, from two different Photon printers:

![ChartNoLCD-photon1](https://user-images.githubusercontent.com/52144433/61019581-4a490c80-a360-11e9-8279-496c3368ccc5.png)
![ChartNoLCD-photon2](https://user-images.githubusercontent.com/52144433/61004487-ba896b00-a32b-11e9-8607-24fb0cd1496b.png)
![ChartLCD](https://user-images.githubusercontent.com/52144433/60999349-96745c80-a320-11e9-9ce8-884c09e6aa1e.png)
