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


--------- translated ----------

If you are already familiar with Arduino or similar things: Yes, there is also a fast lane: In the UIFlow IDE there is the possibility to toggle the * Python code *. Take a look at this with the sample code from [Introduction](# Introduction). You can then program directly in Python after completing the [Downloads](# software downloads) section.

### Software downloads
The [download page](https://m5stack.com/pages/download) from M5Stack offers several programs for all major platforms (Windows, MacOS and Linux):

[[/images/tvoc/m5downs.png]]

We need M5Burner. Please download and install the version for your operating system. You may also need the CP2104 driver (probably not on Linux). This is all you need to know if you are following the * easy way *.

The UIFlow desktop IDE corresponds to the M5Stack server, so you can run the development environment directly on your computer. We will prefer to use this method, as we then do not necessarily need a WiFi connection for the controller.

** Attention MAC users **: Please use the * beta * version of UIFlow. You may have to do the installation in the system settings
Allow unsigned programs.

Arduino IDE is a completely different type of tool. While the Atom is not an Arduino in terms of physical layout, it is largely software compatible. The M5Stack library gives your Arduino IDE access to all functions of the atom and sensors. No * Blockly * and no * Python * - but we haven't talked about that yet.

** Further information and instructions can be found at M5Stack **

 * [Quick Start](https://docs.m5stack.com/#/en/quick_start/atom/atom_quick_start_uiflow)

 * [RGB](https://docs.m5stack.com/#/en/uiflow/hardware?id=rgb)

 * [PDF with extensive description](https://flow.m5stack.com/download/M5GO_User_Manual_en.pdf)

 * [Firmware Update Video](https://m5stack.oss-cn-shenzhen.aliyuncs.com/video/%E6%95%99%E7%A8%8B/Firmware%20Upgrade/A1%20-%20Firmware%20Upgrade .mp4)

 * [IDE Video](https://m5stack.oss-cn-shenzhen.aliyuncs.com/video/%E6%95%99%E7%A8%8B/UIFlow%20Desktop-IDE/UIFlow%20Desktop-IDE%20Tutorials .mp4)

Attention: This information is partly for a different controller than the Atom Matrix and only in English. 


### Introduction
All controllers sent by the ZKM are already equipped with the start program. However, it can happen that something goes wrong during programming and we then have to restore this initial configuration with M5Burner.

To start, we unpack all the components and connect the controller, sensors and the I2C hub using the cables supplied. These 4-colored cables are of different lengths, but otherwise the same. So you don't have to be careful which cable was in which box.

The black USB cable is connected to the computer and then plugged into the controller next to the I2C cable. After that, all LEDs should be on
Controller light up red.

[[/images/tvoc/appBoot.jpg]]

There is a notched switch on the side of the controller. When pressed, the controller will restart. This is the reset button.

[[/images/tvoc/resetSwitch.jpg]]

The entire area with the LEDs is also a push button. You feel and hear the click when you press it.

[Click-Video](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/click.m4v)

The controller can start in 3 operating modes

  * Network Mode - for connecting to UIFlow on the Internet
  * USB Mode - to connect to UIFlow via USB
  * Application mode - Starts the last programmed application

If we switch on the controller normally - i.e. plug in the USB cable, they start in application mode.
Without special programming of the LEDs, all LEDs are switched to red, see above.

If you press the LED button (and keep it pressed) and briefly press the reset button, the controller switches to one
Selection mode, which is indicated by changing the color green - blue - yellow / purple.

<video width = "320" height = "240" controls>
  <source src = "https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/selectUsbStart.m4v" type = "video / mp4">
</video>

[Select-Video](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/selectUsbStart.m4v)

The point in time at which you release the LED button determines the further operating mode. To work with UIFlow in USB mode you have to
we let go at ** blue **. The LED field then also remains blue. If not, it was too fast or too slow - please try again.

When the LEDs light up blue, you can start the UIFlow IDE. Select the correct "COM" interface and the controller on the left
second row, that's the atom matrix.

[[/images/tvoc/m5flow1.png]]

But what is the * "COM" interface *?
Depending on the computer and operating system, the USB connection to the controller is either found immediately or not. Then an additional program has to be installed, the CP2104 driver, as indicated above. When this is done, should be in the AUselection field for "COM"
something to be found. You may have to test various settings, click on "Refresh" and see whether "Connected" is displayed (both at the bottom left in the UIFlow window).

Please restart the UIFlow IDE after you have installed the driver for the COM interface and connected the controller via USB. It may also be necessary to restart your computer.

[[/images/tvoc/m5connected.png]]

When "Connected" is displayed, you are ready to load the first program onto the controller. An example program can be found in the repository at [this point](https://github.com/digital-codes/critical-workshops/blob/main/tvoc/example1.m5f) (* right click to download *). It is possible (especially with a MAC) that the example gets a different file extension when it is downloaded and is therefore no longer recognized by UIFlow. Then either rename it again to * example1.m5f * or [download] the whole repository as a * ZIP * file (https://github.com/digital-codes/critical-workshops/archive/main.zip) and then unzip. The file is then in the subdirectory * tvoc *.

Load the program onto the computer and open it with UIFlow via the menu at the top right: * Open *

[[/images/tvoc/example1.png]]

The program is then loaded onto the controller, also via the menu at the top right with * Download *. After that it should be on the controller
executed as [seen here](https://raw.githubusercontent.com/wiki/digital-codes/critical-workshops/images/tvoc/example1.m4v)

If that works, there are a few more basic examples you can use before developing your own programs:


** Attention **: If you write the configuration to the controller with M5Burner, a WLAN configuration is also generated.
If you do not enter anything or the correct configuration here, the controller may try for a very long time after starting,
to establish a connection with invalid data. There is no LED display - the display on the controller remains black.
The method described above for selecting the USB mode should still work, at the latest after you have connected the USB cable 
pulled and stuck again. 



### Basic examples
** System configuration **

When creating a new program in UIFlow, in addition to the correct controller * Atom Matrix *, the two sensors must also be configured. This is done in the left panel by adding the appropriate ** Units **, with the large ** + ** sign.

[[/images/tvoc/tvoc-add-unit.png]]

Mark the units * BPS * and * TVOC * in the selection.

[[/images/tvoc/tvoc-units.png]]

Then the two sensors are visible in the * Features * in the middle panel under * Units *.

[[/images/tvoc/tvoc-features.png]]

For each of the two sensors, different functions are then made available for selection when clicked. For the * BPS * sensor, for example, these are * getTemperature * and * getPressure *.

[[/images/tvoc/tvoc-bps-functions.png]]

The * TVOC * sensor offers comparable functions. The control for the LEDs can be found at * Hardwares * / * RGB *.

[[/images/tvoc/tvoc-leds.png]]

The other features used in the examples below are below in the categories

 * Logic
 * Math
 * Loops
 * Timer
 * Variables

With a little trial and error, you will surely find your way around.

Please note that all functions that you add to the program must form a coherent block, which is inserted below the yellow ** SETUP ** symbol (at least that applies to the simple examples here at the beginning).


** Reading out the temperature sensor **

The sensor should not be read out just once, but permanently. To do this, you need a * while * loop from the * Loops *. Insert the simple * True * symbol from the * Logic * category as a condition.
Read out the sensor within the loop and display different color patterns on the LED matrix depending on the temperature. The following areas are provided in the example:
 * <20 °
 * <22 °
 * <25 °
 * <27 °
 * Otherwise

Use the comparison operator ** = ** from the * Logic * department for the query. Change the operator to less than * <*, before that insert a query from the sensor * get "bps0" temperature * and then the temperature value from the * Math * department.

The queries cannot be written with several simple * IF * s one below the other, but they have to be * nested *:

[[/images/tvoc/tvoc-loop-nested.png]]

Since the graphical * Blockly * programming is translated into * Python *, this can also be written with the simpler * else-if * syntax. You can generate the * else-if * using the top * if * (with the gear symbol) in the * Logic * department. With the number wheel, further * else-if * and the final * else * branch can be set under the first * if *.

[[/images/tvoc/tvoc-loop.png]]

In this case, the * Wait 1s * block at the end is only used to save power, since query and display do not have to be carried out at the highest speed.

Optimization can still be achieved by using a variable. The variable is defined in the * Variables * department with any name, e.g. * temperature * and can then also be called up here. Then the sensor is read out at the beginning of the loop and the value is saved in the variable. The variable is then used in the comparison operations, but no more sensor interrogations are carried out. This method reduces the number of times the sensor is accessed within one loop pass. Access to variables is faster and more energy efficient.

[[/images/tvoc/tvoc-loop-variable.png]]

Now load the program * tvoc-loop * from the code repository onto your controller. After the start, the blue or green display will usually be active. If you heat the BPS sensor, e.g. with your hand or breathing air, the temperature display should change. Please note that the sensor is heated, not the controller.

** Reading out the TVOC sensor **

The * TVOC * sensor offers not only 2, but 8 values. At the moment only the * eCO2 * value is of interest. The other values ​​can be derived from the [data sheet](https://www.sensirion.com/fileadmin/user_upload/customers/sensirion/Dokumente/9_Gas_Sensors/Datasheets/Sensirion_Gas_Sensors_Datasheet_SGP30.pdf) of the sensor from the manufacturer Sensirion. Unfortunately, the description of M5Stack does not contain all information.

It is used in the same way as the temperature sensor. The * eCO2 * value calculated by the sensor corresponds approximately to the CO2 content in the room air and is specified in * ppm * (parts per million). The indoor climate can be deduced from the CO2 share. The CO2 content is usually around 400ppm. Less than 300ppm indicate a defect in the sensor or incorrect programming. The "green area" is between 400 and 800-1000ppm. Beyond that, how quickly it gets "bad" is somewhat difficult to define. We refer, for example, to the report by the [Federal Environment Agency](https://www.umweltbundesamt.de/sites/default/files/medien/pdfs/kohlendioxid_2008.pdf). Quote:

> In Finland the maximum permissible CO2 concentration in the indoor air under normal weather conditions is 1200 ppm. The Norwegian and Swedish guidelines provide for a maximum CO2 concentration of 1000 ppm for living rooms, schools and offices.

As a rule of thumb you may use the following categories:

  * Up to 1000ppm: harmless
  * 1000 - 2000ppm: ventilation necessary
  * Above 2000ppm: leave room

The TVOC sensor reacts very sensitively to blowing, the values sometimes go well over 5000ppm.

**Summary**

You are now able to read the basic values * CO2 * and * temperature * from the two sensors, assign the values to certain areas and implement a suitable display on the LED matrix. 


### Advanced example
** You need the access data of your WLAN and a token from the workshop **

The * Atom Matrix * controller not only has an LED display, but can also be via your WLAN
Establish an Internet connection via which you can send the sensor data to a server.

We have set up a public [*Dashboard*](https://viz.ok-lab-karlsruhe.de/d/iTuIj08Mk/workshop?orgId=1) for this purpose.
If you received a token and a number in the workshop, you will see your sensor data there under this number.

[[/images/tvoc/tvoc-dashboard.png]]

The program reads the two values ​​in a loop and transfers them to the OK Lab server with an * HTTP POST request *.

[[/images/tvoc/tvoc-net.png]]

All you have to do is enter your WLAN access data and the token. If there are any errors, you can use the color coding
find out where the problem is. If everything goes well, the display should pedal between blue-green (start of transmission) and green (transmission completed). The waiting time is preset to 15 minutes. You should not permanently decrease this value.

The code * tvoc-net * can be found in the code repository.

You can also transfer the remaining sensor data to the dashboard. Please use the following * keys *

 * pres (air pressure from the BPS)
 * h2 (h2 and remaining values ​​from TVOC)
 * eth
 * tvoc
 * baseiaq
 * baseco2
 * basetvoc

You can create a new * key * using the ** + ** at the bottom of the * create map * block.

[[/images/tvoc/tvoc-add-key.png]]



** Attention **: If the WLAN access data is not correct, the connection setup will be repeated very often. During this time there is no LED display. If you do not see any display after programming, the WLAN is probably not configured correctly.


### We'll do everything else in the workshop. 
