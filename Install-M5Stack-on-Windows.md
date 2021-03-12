# Installation of the M5 Sensor Tools -- Windows
A working internet connection is mandatory
Its recommanded to download and unzip the [git repository](https://github.com/digital-codes/critical-workshops/archive/main.zip)

## Download software and install drivers

* For Windows: download our bundle [m5-software-w10.zip](https://cloud.ok-lab-karlsruhe.de/index.php/s/Y6Pc9Fz9yYx5KyS) and unzip
* Run once: driver\1_ftdi\1_CDM1228_Setup.exe
* optionally (only, if needed later) see: driver\2_dotnet driver\3_optional_CP210x
* Create shortcuts somewhere (Desktop?) to start these programs:
    * uiflow\bin\UIFlow-Desktop-IDE.exe
    * m5burner\bin\M5burner.exe


<!---

* Download required software from [m5-website](https://m5stack-store.myshopify.com/pages/download)
* Drivers for ESP8266 V2 (CP2102) for Windows
    * [Windows 10](https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip) - Windows 10 should be able to automatically download these
    * [Windows 7/8/8.1](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip) - 32-bit version - **not** supporting 64-bit version OS
    * [~~CP210x Treiber via m5stack~~ (dysfunctional link 2021-03-10)](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/drivers/CP210x_VCP_Windows.zip)
    * Extract the CP210x Driver and install them
        * CP210xVCPInstaller_x64_v6.7.0.0 for Win10x64
        * CP210xVCPInstaller_x86_v6.7.0.0 for Win10x32
        * CP210xVCPInstaller_Win7_v5.40.24 for Win7
    * Check if the driver was installed correctly and note down the COM port
        * Press (<SUPER/WIN+R>, type: `devmgmt.msc`), go to *Connections (COM & LPT)* and check USB Serial Port COM number.
        * If you see an error (e.g. Device could not be loaded, Error Code:10 etc.), try installing an alternative [driver (FTDI CDM)](https://www.ftdichip.com/Drivers/CDM/CDM21228_Setup.zip).
        * Don't forget to note down the COM port after installation
    * [M5Burner](https://static-cdn.m5stack.com/resource/software/M5Burner.zip)
    * [UIFlow-Desktop-IDE](https://static-cdn.m5stack.com/resource/software/UIFlow-Desktop-IDE_Linux.zip)
* Extract and start the m5Burner
    * You might need MS *.net Framework* 3.5; Win10 usually installs it automatically, if not use this [link](https://download.microsoft.com/download/2/0/E/20E90413-712F-438C-988E-FDAA79A8AC3D/dotnetfx35.exe) to download the software and install it.

-->



### M5Burner

To flash the M5 Sensor with the required software, you need the M5Burner

* Start M5Burner.exe
* select *ATOM* in the left menu bar 
* *download* within *UIFLOW(Matrix)*  
* COM port and baud rate (115200 or 750000) settings at the top menu bar 
* Press *BURN* and to write the firmware image 
    * Type in the credentials of your local WiFi connection
* *Burn Successfully* means: the flash process is completed
* *COM Monitor*, open on top right
    * reset ATOM
    * watch boot messages
    * copy and take a note of the printed YOURAPIKEY 

```
[...]
       _  __ _               
 _   _(_)/ _| | _____      __
| | | | | |_| |/ _ \ \ /\ / /
| |_| | |  _| | (_) \ V  V / 
 \__,_|_|_| |_|\___/ \_/\_/  

APIKEY: YOURAPIKEY
MicroPython d8113bc60-dirty on 2021-01-22; M5Stack with ESP32
Type "help()" for more information.
>>> 
```

* Press the *close* button and exit the program

## UIFlow-Desktop-IDE

* Start the UIFlow-Desktop-IDE.exe
* Select the COM port, the device (the one with the dots in a quadriangle), your favourite language and design and press OK-Button
* The program starts and you should see the message *connected* in the top right corner
* Import an example (\*.m5f File)
    * At the bottom of the UIFLow-Desktop-IDE you see a small menu reading the COM port 
    * Click on the small folder symbol to import a \*.m5f File
    * The explorer will open, you can choose the one from the critical-workshops git repo
        * In the explorer window, navigate to critical-workshops-main\tvoc\ and select *example1.m5f* and click OK-Button
        * If a java-script error window appears, ignore it by clicking the OK-Button
    * To write the code to the M5Stack, click on the small button, right to the import button in the bottom menu.
    * The program will inform you in the top right corner if everything was transferred correctly. 
    * Your M5Stack will show a line in alternating colors of magenta and green. 

## Soft-Reset the device

* Click and hold the black screen button (entire screen), then press the small grey button at the side 
* Release the small grey button
* When the screen LED is blue, release the screen button (you are in the USB mode)
* You can now upload *.m5f Files* from the UIFlow-Desktop-IDE again 

---

