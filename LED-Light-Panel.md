#### Table of Contents
[Downloading Arduino IDE](#Downlaoding_Arduino_IDE)
<br>
[Krunch Lights](#Krunch_Lights)
<br>
[Opening in Eclipse](#Opening_in_Eclipse)

<a name ="headers"/>

# Downloading_Arduino_IDE
1. Go to the Arduino website [_here_](https://www.arduino.cc/en/main/software)
2. Click the appropriate download option depending on your computer
3. Select the _Just Download_ option under the donation prices
4. Application should download in the bottom left of the screen. 

# Krunch_Lights
###   Displaying Text & Patterns:
1. Start with   :                        void loop() {

2. To make text appear (Hex colors) :    displayText("insert text here", 0xColorOfText, 0xColorOfBackground);

3. To make a pattern appear:             water();
                                         rainbow();
                                         checkerboard(0xcolor1, 0xcolor2);
                                         crosslines(0xcolor1, 0xcolor2);
                                         line(0xcolor);

4. To turn off:                           powerOff();

5. End with  :                            }

###  What the Patterns do
* Water: Rain droplets fall down to pool at the bottom; pool gradually rises 
* Rainbow: Lots of colors appear 
* Checkerboard: Two-color checkerboard rolls across screen
* Crosslines: Two different colored lines move across screen in different directions.

###  The Code
The Sponsor list is copied from VS code and put into Lights Simulator file in eclipse (Main.java) Put current data into file to keep updated. Copy and paste it into file.
![](https://i.imgur.com/wM1jtR9.png)

# Opening_in_Eclipse
###  Opening Java Files In Eclipse
1. Save files in an easily accessible folder
2. Open Eclipse
3. Click the "Import existing projects" option
4. Next to _Select root directory_ click "Browse"
5. Navigate to previously saved file
6. Click "Finish"
7. Selected files should open in Eclipse
 Opening code from open file
1. In the left tab, under _Package Explorer_ double click the file name or click the dropdown arrow to the left of the file name
2. Continue to click dropdown arrow until name of wanted code is visible
3. Double click the code
4. Code should open in editing window
5. Click where you want to edit and begin typing
###  Other info
1. To close an existing open window of code in the editing window, click the X next to the code name. X should turn red if you hover mouse pointer over it
2. To undo a previous move push _command_ + _Z_ on the keyboard (MAC) or _CTRL_ + _Z_ (Windows)
3. To save project: File, Save as | name your project and save to the right folder | 
4. To open another editing tab at the same time double click on another code name in the _Package Explorer_ left sidebar and it will appear in another tab in the editing area. To navigate between tabs click on their name next to the X. 
5. To locate errors in the code look at the bottom of the screen to the _Problems_ Tab. Errors will be displayed here under the _Warnings_ section. Click the dropdown arrow next to _Warnings_ and double click on the arrow to navigate to it in order to edit. 



