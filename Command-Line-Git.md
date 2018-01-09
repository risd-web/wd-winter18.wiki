This is a list of terms and commands you need to know to use your terminal for interfacing with programs on your computer, git version control, and github.

## Key Terms
_**Shell**_ - The shell is a command line interface for running programs on your computer.

_**Terminal**_ - The program we use to interact with the shell is called a terminal program. If you are on Mac or Linux, you already have a good one of these. If you are on Windows you can download a shell and terminal program that works as well as the one on Linux. Windows does have a command shell, however it runs on the old MSDOS program rather than a Unix heritage.

_**Command Prompt**_ - The prompt your terminal displays when waiting for your command. Usually looks like: `Your-User-Name-Computer:~ Working_Directory$`

_**Directory**_ - Another name for folder.

_**Working Directory**_ - The folder your terminal is currently pointing to.

_**PATH**_ - The series of steps you took to get to a particular directory or file. A PATH lists the directories you stepped into to get to a file or folder, and separates each step with a forward slash. Ex. `Users/BobbyJoe/Documents/Code/WinterSession2018/index.html`

_**GIT  Version Control**_ - A Version Control System is just software that helps you control (or manage) different versions of something (typically source code). Git is a local (meaning stored on your computer) form of version control that we run via our computer's terminal. The main point of a version control system is to help you maintain a detailed history of the project as well as the ability to wok on different versions of it. Having a detailed history of a project is important because it lets you see the progress of the project over time. If needed, you can also jump back to any point in the project to recover the data or files. It’s like clicking the undo button in a word document, except git version control is substantially more powerful. Git also gives you the ability to:
- label a change
- give a detailed explanation of why a change was made
- move between different versions of the same document
- undo change A, make edit B, then get back change A without affecting edit B

_**GitHub**_ GitHub is an online (remote) repository for storing files and commits for a project. It's like the google drive, where you can save files online, create and edit documents, work on a document simultaneously with people working on other computers, and give access to other people to read or modify certain files or folders. Git does the same thing, but with code, and it saves the history of revisions to files and folders.

_**Commit**_ - Git thinks of its data like a set of snapshots of a mini filesystem. Every time you commit(save the state of your project in Git), it basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot. You can think of it as a save point in a game - it saves your project's files and any information about them. Everything you do in Git is to help you make commits, so a commit is the fundamental unit in Git.

_**Repository/Repo**_ - A repository is a directory which contains your project work, as well as a few files (hidden by default on Mac OS X) which are used to communicate with Git. Repositories can exist either locally on your computer or as a remote copy on another computer. A repository is made up of commits.

_**Working Directory (When Referring to GIT)**_ - The Working Directory is the files that you see in your computer’s file system. When you open your project files up on a code editor, you’re working with files in the Working Directory. This is in contrast to the files that have been saved (in commits!) in the repository. When working with Git, the Working Directory is also different from the command line’s concept of the current working directory which is the directory that your shell is “looking at” right now.

_**Staging Area/Staging Index/Index**_ - A file in the Git directory that stores information about what will go into your next commit. You can think of the staging area as a prep table where Git will take the next commit. Files on the Staging Index are poised to be added to the repository.

_**Checkout**_ - A checkout is when content in the repository has been copied to the Working Directory.

_**Branch**_ - A branch is when a new line of development is created that diverges from the main line of development. This alternative line of development can continue without altering the main line. You can think of a branch as where you make a save point in a video game and then decide to try out a risky move in the game. If the risky move doesn't pan out, then you can just go back to the save point. The key thing that makes branches incredibly powerful is that you can make save points on one branch, and then switch to a different branch and make save points there, too.

_**SHA**_ - A SHA is basically an ID number for each commit. Here’s what a commit’s SHA might look like: `e2adf8ae3e2e4ed40add75cc44cf9d0a869afeb6\`. It is a 40-character string composed of characters (0-9 and a-f) and calculated based on the contents of a file or directory structure in Git. “SHA” is shorthand for “Secure Hash Algorithm”.

## BASH Commands for Interfacing with Your Computer Via the Terminal
These are the commands you will use inside your terminal to navigate to your project folders, create directories and files, move them, edit them, rename them, or remove them. Type these commands into your terminal to perform the action. Do not include the `<>` marks in your commands, they are there to signify a variable (referred to as argument) where you will need to include specific information.

_**pwd**_ - Print Working Directory. Prints the PATH to the Working Directory (the directory your terminal is currently pointing to).
```BASH
pwd
```
_**ls**_ - List. Lists the names of all of the visible files and folder in the working directory
```BASH
ls
```
`ls -a` is a modifier to the `ls` command that will list all of the visible and hidden files and directories in the working directory.
_**cd**_ - Change Directory. Allows you to move into a different directory. Include the PATH to the directory you would like to move into.
```BASH
cd <folderName>
```
_**mv**_ - Move. Allows you to move files or folders into a different directory. Include the PATH to the files and directories you would like to move, and the PATH to the directory you would like to move them into.
```BASH
mv <nameOfFileYouWantToMove> <whereYouWantToMoveIt>
```
`mv` can also be used to rename a file or folder by having the first variable be the current name of the file and the second variable be the name you want to change it to. `mv <currentFileName> <newFileName>`

There are special names for folders that can be used with terminal commands like `cd` or `mv`. `..` stands for parent directory, `.` stands for working directory, `/` stands for root folder, `~` stands for home directory.

_**mkdir**_ - Make Directory. This command creates a new folder in the working directory.
```BASH
mkdir <nameOfDirectory>
```
_**touch**_ - Create a new file. This command creates a new file in the working directory.
```BASH
touch <nameOfFile>
```
_**rm**_ - Remove. This command can be used to delete a file or folder.
```BASH
rm <nameOfFile>
```
To delete an entire folder you will need to use the command `rm -r <folderName>`
