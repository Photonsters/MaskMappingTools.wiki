To measure the screen brightness as a function of position, we construct a grid that installs in place of the vat, dividing the screen into 66 10mm x 10mm sectors, and a holder for a light-dependent resistor (LDR) that fits into each grid position. This allows you to make an accurate map of your screen illumination that can hopefully later be converted into a mask. 

* Make the grid and LDR holder [at Thingiverse](https://www.thingiverse.com/thing:3728374).  Also included are two .photon files that illuminate the entire screen for 11x 30-second intervals, allowing you adequate time to make all the measurements. One is all-white (LCD off) and one is all-black (LCD fully on).

![HolderSTL](https://user-images.githubusercontent.com/52144433/60999675-5a8dc700-a321-11e9-967a-efdb2b348029.jpg)
![GridSTL](https://user-images.githubusercontent.com/52144433/60999684-611c3e80-a321-11e9-8a70-29b7efc8152f.jpg)

* Get a light-dependent resistor (LDR) and an Arduino Uno board to build this simple Arduino circuit:

![Arduino LDR Circuit](https://user-images.githubusercontent.com/11083514/60633244-a90f0300-9e01-11e9-833f-33e856c5bd23.png)

* Install your LDR into the holder and wire everything up to your Uno.

![LDR1](https://user-images.githubusercontent.com/52144433/60999353-96745c80-a320-11e9-9b0d-2c4c056b6b67.jpg)
![LDR2](https://user-images.githubusercontent.com/52144433/60999354-96745c80-a320-11e9-9202-ada9cce72bfc.jpg)
![UnoLDRMeter](https://user-images.githubusercontent.com/52144433/60999348-96745c80-a320-11e9-916a-c52e995ceb5e.jpg)

* Download the [Lightmapping Arduino Sketch](/Photonsters/MaskMappingTools/tree/master/light-meter-LDR-ArduinoSketch), and install it to your Uno using the [Arduino IDE](https://www.arduino.cc/en/main/software).

* Download one of the binary [Lightmapping Grid Sketch](https://github.com/Photonsters/MaskMappingTools) for your platform (or get the source folder and the [Processing IDE](https://processing.org/download/).  With the Arduino project connected to your PC, start the Processing sketch.  If the Arduino is properly communicating with the app, you will see a grid of values that changes with light exposure to the LDR.



* Download the .photon files [at Thingiverse](https://www.thingiverse.com/thing:3728374).  Plug your wired Uno board into your PC and run the print the all white one.