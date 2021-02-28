*Die deutsche Version ist [hier](tvocDe)*

## Setup
The sensor setup requires 4 components plus cables. 
We aim to provide a small platform to mount the sensors onto. 
If this fails, our arrangement will be a bit messy like the one below. However, it should work alike.

[[/images/tvoc/setup1.jpg]]

### Microcontroller 
ESP32 based development kit [Atom Matrix](https://m5stack.com/products/atom-matrix-esp32-development-kit)

[[/images/tvoc/atom.jpg]]

Inside, the Atom looks like this:

[[/images/tvoc/atomInside.jpg]]

We can see a small integrated circuit (*IC* or *chips*), resistors, capactors, 
the USB connector and some other components mounted on a 
small *printed cicruit boaord* (PCB). 
The actual microcontroller is another IC located on the opposite side of the PCB, invisible but similar.



### TVOC Sensor
TVOC/eCO2 Gas Sensor Unit [SGP30](https://m5stack.com/products/tvoc-eco2-gas-unit-sgp30)

[[/images/tvoc/tvocSensor.jpg]]

### Temperature Sensor
Temperature and barometric pressure [BMP280](https://m5stack.com/collections/m5-unit/products/barometric-pressure-unitbmp280)

[[/images/tvoc/baroSensor.jpg]]

### I2C Hub
To connect all of the above we need the [hub](https://wiki.seeedstudio.com/Grove-I2C_Hub/) 

[[/images/tvoc/hub.jpg]]

### Cables
We need 3 cables to connect sensors and controller to the hub. The have different length but essentially the same function. 

We also need a USB cable to hook up the Atom to your computer

[[/images/tvoc/usbCable.jpg]]


## Software
We need to write a program to tell the microcontroller (the *atom*, remember?) how to read
the sensor values and how to show the results to us.

In order to accomplish this, we need a couple of tools as shown below:

[[/images/tvoc/swarch.jpg]]

From left to right, counterclockwise:
 * The atom and the sensors
 * Your computer, attached to the atom with a USB cable
   * Your computer needs to run a program called *M5Burn*, which does some basic things with the atom via the USB cable.
   * Your computer needs to open a webpage on the M5Stack server called [*M5Flow*](https://flow.m5stack.com/) which allows you to write the program for the atom. M5Flow also connects to your atom - not via USB but via the internet directly. This is the reason why your atom needs to connect to the internet as well. So, you must provide it with your wireless credentials. This is done with M5Burn. **Sounds complicated?** We're here to help.
 * M5Stack server provides you with a list of all the capabilities of your sensor system and how you can use them. It also takes care of translating **Your Program** into a format suitable for the microcontroller: computers read numbers while humans read letters and words - or pictures.

In case you've never written a program before: don't be afraid! On our *easy track* it'll be easier than you might think.

In case you're already familiar with Arduino or similar stuff: yes, there is a fast track as well. Skip over to the [quick intro](#quick-intro) after checking the [downloads section](#software-downloads).


### Software Downloads
The [download page](https://m5stack.com/pages/download) of M5Stack provides a couple of programs for all major platforms (Windows, MacOS and Linux):

[[/images/tvoc/m5downs.png]]

We need M5Burner, please download and install the version for your operating system. You might also need the CP2104 driver (probably you don't if on Linux). This is all you need if you follow the *easy track*.
We have more detailed instructions for Linux: [[Install M5 Stack on Linux]].

The UIFlow-Desktop-IDE is the equivalent to the M5Stack server, so you can run the development environment directly on your computer. Please note: we couldn't test this approach yet. So if you get stuck we might not be able to help immediately.

Arduino-IDE is a completely different kind of tool. While the atom is not an Arduino with respect to physical layout it is software compatible to a large extent. The M5Stack Library gives your Arduino-IDE access to all the features of the atom and the sensors. No *blockly* neither *python* though - but we didn't talk about that anyway yet.

### Standard Intro


Follow these steps to *burn* an image/firmware onto the device:

1. connect the ATOM device via USB3-cable to your computer
2. start m5burner and select the correct COM interface
3. select the correct device on the left (ATOM with 5x5 LEDs)
4. select the latest firmware of `UIFlow_Matrix` from the drop down list, at the time of writing version 1.7.2
    * download
    * burn, you shhould get

        ```
        =================
         Burn Successfully 
        =================
        ```
5. open the serial output of the device in the m5burner via *COM Monitor*
6. restart the device (button at the "left" side, if cable at bottom), look at the end of the boot messages and take a note of your APIKEY, copy&paste it into a document for your reference and later use

        APIKEY: YOURAPIKEY
7. The device creates a WiFi access point and you need to connect to it via your WiFi. The WiFi is named 'M5-YOURAPIKEY`
    * Android devices don't like WiFi without internet access and might switch your WiFi connection back to another, known-to-work WiFi: deactivate the option 'Smart network switch' under 'Connections -> WiFi -> Advanced'
8. Start your browser (you know and use [firefox](https://www.mozilla.org/en-US/firefox/new/) already, right? But for now use the one you have) and connect to IP/URL: [192.168.4.1](http://192.168.4.1/), there select your wifi and configure the password of the wifi
    * If you get the warning `×_× WiFi connection failed Click here return configure page.`, then try again (password wrong?)
    * success indicated by `^_^ WiFi connection success Reset device now ..`
        * reset the ATOM with the button at the side and your ATOM should now connect to your network, indicated at startup by a red glow (*Wifi connecting*), followed by a blue one (*Wifi connection success*). After that the default program shows a green glow.
9. Go to the web page [flow.m5stack.com](https://flow.m5stack.com/) 
    * configure YOURAPIKEY in the application - burger menu top right - settings


### FastTrack Intro
... not yet written ...

### Example Program
This very simple example program can be used to very your setup and also to give you 
a first impression of programming, using a visual tool.

The *atom* processor (or microcontroller) we are using has a small number of peripherals.
Peripherals are features which enable some kind of information exchange between the
user and the device. The standard terminology is *input and output interfaces*. In this case
we have 25 color LEDs arranged in a 5 by 5 matrix on the top side of the processor. 
At the same time the LED matrix as a whole can be used as a press-button, thus indicating an action 
from the user to the machine.

The example will display a green diagonal bar on the LED matrix, which is 
replaced by an orange diagonal bar in the opposite direction after one second. Then, after another
second, we go back to the initial green bar and so on.

The behaviour is shown in this little 
[video](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/example1.m4v)

The corresponding program is shown here:

[[/images/tvoc/example1.png]]

Later on, when we discuss the programming environment, you can download the 
[actual code](https://github.com/digital-codes/critical-workshops/blob/main/tvoc/example1.m5f)  
and import it into the M5flow environment


