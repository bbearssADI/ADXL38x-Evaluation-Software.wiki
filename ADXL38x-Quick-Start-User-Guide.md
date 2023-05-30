Welcome to the ADXL38x-Evaluation-Software wiki!

### FEATURES
* Flexible inertial sensor evaluation platform
* Controller board and interface board operate with interchangeable evaluation boards
* Separates device under test (DUT) from controller for accurate environmental testing
* Data capture at maximum device output data rate (ODR)
* Continuous stream to file data recording
* Standard USB cable for power and communications
* PC-based graphical user interface (GUI)
* Fast, easy installation

### GENERAL DESCRIPTION

This user guide describes the evaluation software that interfaces with the ADXL380 and ADXL382 accelerometers. For more information on performance details, see the ADXL380/ADXL382 datasheet. The EVAL-SDP-CB1Z is the system demonstration platform controller board from Analog Devices, Inc. The SDP-B is part of the Analog Devices system demonstration platform (SDP). SDP controller boards provide a means of communicating with the sensor from the PC. The EVAL-SDP-INTERZ is an SDP interface board. This board serves as an interposer between the SDP controller board and the evaluation board. The interface board is designed to be compatible with various Analog Devices inertial sensor evaluation boards. The EVAL-ADXL38x-1ZP is an evaluation board that is separate from the interface board to allow easier manipulation of the device for testing (rotating, shaking, vibration testing, shock testing, etc.). The evaluation board is connected to the interface board via a 10-pin cable connector. This user guide provides an overview of how to use the application software. The functionality of the software is described with examples provided where appropriate. Figure 1 shows the required hardware.

<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/HardwareSetup.jpg">
</p>
Figure 1: what is included in the kit? a) One EVAL-SDP-CB1Z, b) One EVAL-SDP-INTERZ board, c) One EVAL-ADXL380-1Z board, d) One Standard A to Mini B USB cable, e) Two 10-pin Harwin Datamate L-Tek cable to board connectors, f) One 10-pin Harwin Datamate L-Tek cable connector.

## SETTING UP THE EVALUATION SYSTEM
### QUICK START
To configure the hardware, follow these steps:

1. Install the application software provided (part of the component evaluation package).
2. Connect the EVAL-ADXL380-1Z to the interface board (EVAL-SDP-INTERZ) using the 10-pin cable connector provided.
3. Connect the SDP interface board to the SDP-B controller board by clipping the 120-pin connectors together (see Figure 2).
4. Connect the Mini B USB cable to the SDP-B controller board and plug the opposite end of the USB cable into the PC. At this point, the set up should look like the one in Figure 3.
5. Start the application software.

<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/HardwareSetup2.jpg">
</p>
Figure 2: Correctly Connected Controller Board and Interface Board: Underside of Controller Board (Left) to Top of Interface Board (Right).

<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/HardwareSetup3.jpg">
</p>
Figure 3: Fully Assembled Evaluation System.
SOFTWARE STARTUP
When the software first starts, it will ask the user to specify which interface board is being used. There are three revisions of this board (Rev 1, Rev 2, and Rev 4). The user can determine which board you are using by looking at the label in the lower right corner. It will say “SDP Interface Board” (which is Rev 1) or “SDP Interface Board Rev. 2” (which is Rev 2). The user can also look at the 6 digits identifier to determine which revision board you have. 301-522 is the Rev 1 board, 301-621 is the Rev 2 board.

<p align="center">
  <img width=40% height=40% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/InterfaceBoardSelect.png">
</p>
Figure 4: Software Startup - Hardware Select.

## ADXL38x GRAPHICAL USER INTERFACE
![Figure 5.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage.PNG)
The ADXL38x Customer Evaluation System provide an easy start evaluating the sensor performance. The graphic user interface is divided into separate tabs, each of which specializes in commonly performed measurements for accelerometer devices. In this way, the evaluation system offers users an immediate ability to capture data for a wide variety of tests without the need to develop a customized hardware and software solution.

On each tab, the Start Data Acquisition and Stop Data Acquisition buttons are the primary ways the user acquires data from the device. Click QUIT PROGRAM located in the lower right of the start-up window to exit the software at any time. Other functionalities shared by all tabs are:

### Memory Register Map
Provides the ability to read the memory register or to take a snapshot of the current memory register values. Click the Read Register Map button for a snapshot of the current memory register values (see Figure below). This also updates the serial number and device ID.

### Software Reset
As described in the ADXL314 data sheet, a software reset command resets the ADXL38x and clears all user applied settings. This returns the part to its default configuration. For example, if the dynamic range was set to 16g (for the ADXL380), a software reset will change the range back to 4g (the default for the ADXL380). Click the SOFTWARE RESET button (see Figure below) to perform a software reset of the ADXL38x device. The software reset command can be issued at any time when the software is not busy performing another action. It is important to note that a software reset will also return the part to standby mode. To read acceleration data from the part, it must be placed in one of the measurement modes (e.g. high performance, reduced bandwidth, etc.).

### Hardware Reset
To perform a hardware reset of the ADXL38x, click the HARDWARE RESET button (see Figure below). This turns off power to the device. Power off can be observed by monitoring the power LED to the left of the HARDWARE RESET button. If the LED is off, power to the device is off. After power has been off for 5 sec, power is restored. It is important to note that a hardware reset will also return the part to standby mode. To read acceleration data from the part, it must be placed in one of the measurement modes (e.g. high performance, reduced bandwidth, etc.).

## Getting Acceleration Data
![Figure 6.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage1.PNG)
In order to stream acceleration data, enable the x-, y-, and z-axes by clicking the corresponding buttons in General Settings:
<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage2.PNG">
</p>
Once this is done, put the part in High Performance mode by setting this in the Power drop down menu in General settings.
<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage3.PNG">
</p>

Click Read Register Map to confirm that device is connected and responding. This will populate the device ID and serial number. It will also detect whether the ADXL380 or ADXL382 is connected.
![Figure 9.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage4_readregmap.PNG)

Click Start Data Acquisition to start streaming acceleration data:
![Figure 10.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage5_datacapture.PNG)
Click Stop Data Acquisition to stop streaming acceleration data.