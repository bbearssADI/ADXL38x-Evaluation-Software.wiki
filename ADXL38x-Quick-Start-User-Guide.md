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

### SETTING UP THE EVALUATION SYSTEM
## QUICK START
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
![Figure 4.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/InterfaceBoardSelect.png)
Figure 4: Software Startup - Hardware Select.

### ADXL38x GRAPHICAL USER INTERFACE
![Figure 5.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage.PNG)

![Figure 6.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage1.PNG)

<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage2.PNG">
</p>
<p align="center">
  <img width=50% height=50% src="https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage3.PNG">
</p>

![Figure 9.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage4_readregmap.PNG)

![Figure 10.](https://github.com/bbearssADI/Eval-Board-Images/blob/main/GUI_frontpage5_datacapture.PNG)