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

**>see the list of commands below for further reference **

git add 'filename' -- Add one or more files to staging (index)

git commit -m "Commit message"  -- Commit changes to head (but not to the remote repository) ** it is very important that you do not commit changes to code without explicit permission**

> Although cloning from a repository is a one step process, committing code has two steps, staging and then committing

<a href="https://imgur.com/1VMoxWN"><img src="https://i.imgur.com/1VMoxWN.png" title="source: imgur.com" /></a>

git status -- List the files you've changed and those you still need to add or commit