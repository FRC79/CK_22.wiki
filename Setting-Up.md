
##### Table of Contents  
[ Installing FRC Update Suite (Driver station)](#Installing_FRC_Update_Suite)

[ Installing VS Code](#Installing_VS_Code) 

[ Installing and using git](#Installing_and_using_git) 
<a name="headers"/>




## Installing_FRC_Update_Suite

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


## Installing_VS_Code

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

## Installing_and_using_git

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