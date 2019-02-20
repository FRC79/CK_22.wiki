### Table Of Contents 

[Using Buttons and the Oi file](#Using_Buttons_and_the_Oi_file)

[The command structure](#The_command_structure)

***

## Using_Buttons_and_the_OI_file

to create a joystick object, go to OI.java and begin by making your controller objects within the public class OI,
create a controller object with the following structure:
``` java 
public Joystick name = new Joystick(UsbPort#);
```
this is creating your own instance of the Joystick class.

once you have your controller, you can begin to create buttons for it.
First you should create the button in public class OI with a similar structure to how you made the joystick
``` java
public Button name = new JoystickButton(name of the controller, button#);
```
you can get a button's number by plugging in the controller and starting the driver station. go to USB devices and click on the controller, when you press the desired button it will display itself on screen, count up to see which it is and use that.

So, your button exists but it has no functionality, to make your button do something you need to go into public OI within public class OI and assign your button to a command as such:
if you'd like the command to be continuously called while the button is down use
``` java
     button.whileHeld(new DesiredCommand());
```
<br/> if you'd like the command only to be called once upon pressing use
``` java 
     button.whenPressed(new DesiredCommand());
``` 
there are other check you can use as well, like WhenReleased. 
here is an example of what these in use may look like:
``` java
IntakeInButton.whileHeld(new IntakeIn());
```
<br/>  in this example as long as the button "IntakeInButton" is pressed the command "IntakeIn()" will keep getting run

 here is an example of what your setup may look like:
``` java 
public class OI {
     public Joystick driver = new Joystick(0);
     public Joystick operator = new Joystick(1);

     public Button grip = new JoystickButton(operator, 5);
     public Button unGrip = new JoystickButton(operator, 6);

     public Button goUp = new JoystickButton(driver, 2);
     public Button goDown = new JoystickButton(driver, 3);

     public OI() {
	grip.whileHeld(new Grip());
	unGrip.whileHeld(new UnGrip());
        goUp.whenPressed(new ElevatorUp());
        goDown.whenPressed(new ElevatorDown());
     }
}
```
***

## The_command_structure 

#> creating a new command
     To create a new command, right click on the commands folder and select "Create new class/command" the type in command and hit enter, then you will need to type in the name for your command and hit enter.
     you will notice that the file is made with some code already inside it, these are all function for you to structure your command.
     Make sure to read the comments before and in each function to discover its purpose.

#> parent functions 
     when you create a command it is important to note that all of the listed functions have a parent in the library, and if you delete an unneeded function from your command it will default to its parent.
     One common example of this is the interrupted() function, it serves to halt the command if it returns true, however if you are making a command that only runs once and has no need to be interrupted, you can delete it from the file and it will default to it's parent which simply ends the command. 

