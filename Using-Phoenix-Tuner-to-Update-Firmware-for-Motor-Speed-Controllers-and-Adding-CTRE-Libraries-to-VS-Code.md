## Updating Firmware for Motor Speed Controllers

Open the Phoenix Tuner application which should be on your desktop currently if you followed the previous instructions. The main page of the application looks like this.  

<img src="https://i.imgur.com/nkJgNjr.png">

Make sure your laptop is connected to the roboRIO using USB. Click the "Install Phoenix Library/Diagnostics" button and wait for it to complete. 

Next navigate to the CAN Devices tab where you able to individually access each TalonSRX, VictorSPX, the Power Distribution Panel, and Pneumatics Control Module. 

The goal for each individual Talon and Victor to have its own unique ID number, which matches the ID number set in the RobotMap file of the code. Talk with the Electrical Lead to figure out which Talon and Victor is going to be used for which purpose. Set names of them accordingly in the Phoenix Tuner app and inside the RobotMap file inside of the code.

In order to update the Firmware for a Talon, select the Talon and in the Field Upgrade Device Firmware box select the correct firmware file. Then hit update Device. 

Click the "Blink" button for a selected Talon and the lights on it should flicker more rapidly than usual. Give the arbitrary ID that you assigned to it in the RobotMap and give it a descriptive name and indicative of its function. Then hit "Change ID" and "Change Name". Repeat this process for all the Talons and Victors. 

