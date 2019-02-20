### Table_of_Contents 
[ Installing FRC Update Suite (Driver station)](#Installing_FRC_Update_Suite)

[ Installing VS Code](#Installing_VS_Code)

[ Installing and using git](#Installing_and_using_git) 

[ Downloading firmware for Talons and Victors](#Downloading_firmware_for_Talons_and_Victors)

[ Using Phoenix Tuner to Update Firmware for Motor Speed Controllers](#Using_Phoenix_Tuner_to_Update_Firmware_for_Motor_Speed_Controllers)

[ Adding CTRE Libraries to VS Code](#Adding_CTRE_Libraries_to_VS_Code)

***
## Installing_FRC_Update_Suite 
[[Back to Top]](#Table_of_Contents)
1. Open Google Chrome
2. Search "national instruments frc update suite" and click on the first link
3. The link for 2019 is "http://www.ni.com/download/first-robotics-software-2017/7904/en/"
![Download page for National Instruments FRC Update Suite](https://i.imgur.com/cdDcuo6.png)
4. Click the download link which is a zip file highlighted in blue
5. Create a free National Instruments account if it asks you to do so
6. After the zipped file downloads, extract it, and open the file called "setup.exe"
![Shows where setup.exe file is within download folder](https://i.imgur.com/Y4UFQpL.png)
7. In the Full Name box type in your full name. In the Organization Box type in Team 79 Krunch. In the Serial Number Box type in the Voucher Code that the coach will give you from the Password/Voucher section of the Team Registration System website 
![](https://i.imgur.com/vSvNK0L.png)
8. After the download, navigate to the installed folder and create a desktop icon for the Driver Station 
9. The Driver Station should be located in the This PC > Windows (C:) > Program Files (x86) > FRC Driver Station Folder
![](https://i.imgur.com/7FJJnjx.png)

***
## Installing_VS_Code 
[Back to Top](#Table_of_Contents)

VS Code is the Integrated Development Environment (IDE) we use to write code and upload it to the robot. It is a little bit tricky to download but this page will go step by step on how to download and use VS Code.

_Note: if you are Windows 7, the .NET framework is required for installing, which is found [here](https://support.microsoft.com/en-us/help/3151800/the-net-framework-4-6-2-offline-installer-for-windows)._

The download links are found [here](https://github.com/wpilibsuite/allwpilib/releases). Scroll to the bottom of the page to find them. 

Three desktop icons should appear after the installation process is over. Click "FRC VS Code 2019".

<a href="https://imgur.com/wrI7ydi"><img src="https://i.imgur.com/wrI7ydi.jpg" title="source: imgur.com" /></a>

When you click the VS Code icon, you will likely see this screen:

<a href="https://imgur.com/cskq1cr"><img src="https://i.imgur.com/cskq1cr.jpg" title="source: imgur.com" /></a>

In the top right corner, click the brown icon with a "W" on it:

<a href="https://imgur.com/EKkq49h"><img src="https://i.imgur.com/EKkq49h.jpg" title="source: imgur.com" /></a>

A popup should appear in the middle when you click the "W" icon. Now search for "Create a new project" in the search bar.

<a href="https://imgur.com/OJ1YzzK"><img src="https://i.imgur.com/OJ1YzzK.jpg" title="source: imgur.com" /></a>

Choose the type of project and name for the project and verify the folder location, type the team number and press "Generate Project".

***

## Installing_and_using_git
[[Back to Top]](#Table_of_Contents)

Git is a tool we use to pull code to and from GitHub. Git comes as both an application for your desktop, as well an extension in visual studio code. 


**>Installing Git Bash and GitHub Pull Requests** 

you can install the Git Bash application by visiting https://git-scm.com/downloads and selecting the download for your operating system ( make sure that after it is installed you restart VS Code, otherwise you will not be able to find the commands)

You can install GitHub Pull Requests through Visual Code Studio in the form of an extension. Navigate to the extension search bar and search for "GitHub Pull Requests" and install the first result.
<a href="https://imgur.com/ImoKaIn"><img src="https://i.imgur.com/ImoKaIn.png" title="source: imgur.com" /></a>

**>Using Git**

when using the git extension, you will send commands through the terminal. In VS Code, use Ctrl+Shift+` to open a new terminal
                                                                   
To start, enter the following command into the terminal "git init" (none of this will work if this step is not completed)

a useful command for downloading code from GitHub to your computer is "git clone 'repository URL'" it will fill the path you are currently editing with all of the files and folders from the repository automatically.

> remember that by default the code will download to the path C:\Users\userName\FolderName

**>see the list of commands below for further reference**

git add 'filename' -- Add one or more files to staging (index)

git commit -m "Commit message"  -- Commit changes to head (but not to the remote repository) ** it is very important that you do not commit changes to code without explicit permission**

> Although cloning from a repository is a one step process, committing code has two steps, staging and then committing

<a href="https://imgur.com/1VMoxWN"><img src="https://i.imgur.com/1VMoxWN.png" title="source: imgur.com" /></a>

git status -- List the files you've changed and those you still need to add or commit

***
## Downloading_firmware_for_Talons_and_Victors <br/>
[[Back to Top]](#Table_of_Contents)

Talons and Victors are small black boxes made by Cross the Road Electronics that control the speed signals that are sent to the motors. 

**Talons look like this:** <br /> 
<img src="http://www.ctr-electronics.com/media/catalog/product/cache/1/image/265x265/c96a280f94e22e3ee3823dd0a1a87606/t/a/talon_srx_photo1.png" width="200" height="200">

**Victors look like this:** <br /> 
<img src="http://www.ctr-electronics.com/media/catalog/product/cache/1/image/265x265/c96a280f94e22e3ee3823dd0a1a87606/v/s/vsx_pic1.jpg" width="200" height="200">

Once they are wired into the Power Distribution Panel on the robot their firmware can be updated. 

The firmware can be accessed at the [Cross the Road Electronics website](http://www.ctr-electronics.com/hro.html#product_tabs_technical_resources). The first link that appears in the installer section of the website should be the latest one. <br /> 
<img src="https://i.imgur.com/hB2opvy.png" width="450" height="300">

Follow through with the installation and the Phoenix Tuner logo should appear on your desktop. If not, it can be found in the This PC > Windows (C:) > Users > Public > Public Documents > Cross the Road Electronics > Phoenix-Tuner folder. 

The icon looks like this: <br />
<img src="https://phoenix-documentation.readthedocs.io/en/latest/_images/tuner-1.png" width="275" height="250">

The firmware files for the TalonSRX and the VictorSPX should be found in the This PC > Windows (C:) > Users > Public > Public Documents > FRC folder. Look for the most recent version of TalonSrx-Application-x.xx-seasonxxxx.crf and VictorSPX-Application-x.xx-seasonxxxx.crf

The latest firmware files at the time this documentation was published is highlighted in the following screenshot.
<img src="https://i.imgur.com/tdB2Z6W.png" width="700" height="550">

***
## Using_Phoenix_Tuner_to_Update_Firmware_for_Motor_Speed_Controllers 
[[Back to Top]](#Table_of_Contents)
1. Open the Phoenix Tuner application which should be on your desktop currently if you followed the previous instructions. The main page of the application looks like this.  

<img src="https://i.imgur.com/nkJgNjr.png">

2. Make sure your laptop is connected to the roboRIO using USB. Click the "Install Phoenix Library/Diagnostics" button and wait for it to complete. It should look like the following after this: 

<img src="https://i.imgur.com/JmPBMLp.png">

3. Navigate to the CAN Devices tab where you able to individually access each TalonSRX, VictorSPX, the Power Distribution Panel, and Pneumatics Control Module. The following is a screenshot from the CAN Devices tab for the ProtoBot: 

<img src="https://i.imgur.com/Toaz5z1.png">

4. In order to update the Firmware for a Talon, select the Talon and in the Field Upgrade Device Firmware box select the correct firmware file. Then hit update Device. Repeat this for all Talons and Victors. The instruction on how to download the firmware can be found on the previous page. 

**The goal is for each individual Talon and Victor to have its own unique ID number. This ID number should match the ID number set in the RobotMap file of the code.**

5. Talk to the electrical lead. He or she will have a specific talon wired to each motor. For example, one talon might be wired to the Front Left Drive motor. Go through all the talons in the Phoenix Tuner CAN Devices list. Click the "Blink" button for a selected Talon and the physical lights on it should flicker more rapidly than usual. In the RobotMap.java file you should have assigned each talon an arbitrary ID. For example, in the RobotMap.java file, if you set the Front left talon equal to ID 1 make sure you set the ID for the Front Left Talon on Phoenix Tuner to 1. Then hit "Change ID". Also, give it a descriptive name that is indicative of its function. Then hit "Change Name". Repeat this process for all the Talons and Victors. 
 
<img src="https://i.imgur.com/BKZozji.png">

## Adding_CTRE_Libraries_to_VS_Code
[[Back to Top]](#Table_of_Contents)
1. Open up your robot code folder in VS Code. 
2. Click on the W icon in the top right area of your screen.
3. Search for "Manage Vendor Libraries".
4. At the top of your screen, a menu will appear. Select “Install new libraries (offline)”.
5. The menu will now display a list of vendor libraries you can install. Check “CTRE Phoenix”, then click “OK”.