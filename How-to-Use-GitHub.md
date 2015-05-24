#How to Use GitHub

##Contents
* [What is Git](#whatisgit)
    - [What is GitHub](#whatisgithub)
    - [What is a repo?](#whatisarepo)
    - [How do I use this 'repo'?](#howdoiusethis)
    - [Some basic Git concepts/commands](#basiccommands)
* [How to collaborate on A Wilderness of Dragons](#howtocollaborate)
    - [Becoming a collaborator](#becomingacollaborator)
    - [Software you will need](#software)
        * [Linux](#linux)
        * [Apple Mac](#mac)
        * [Microsoft Windows](#windows)
    - [Basic Bash commands](#basicbash)
    - [Finally the actual instructions!](#instructions)

##<a name="whatisgit"></a>What is Git?

[Git](http://en.wikipedia.org/wiki/Git_%28software%29) is a [distributed revision control system](http://en.wikipedia.org/wiki/Distributed_revision_control) which, simply put, means a piece of software designed to allow widely dispersed people to collaborate on a project. Thousands of people can work on a project at the same time and Git takes care of the details.

###<a name="whatisgithub"></a>What is GitHub?

[GitHub](http://en.wikipedia.org/wiki/GitHub) is a hosting service for projects. Each project gets a Git repository (repo), a [wiki](http://en.wikipedia.org/wiki/Wiki) and various other tools to aid collaboration.

###<a name="whatisarepo"></a>What is a repo?

A repository is where Git stores all the files for a given project (all versions of all the files, in fact) and is what the user connects to when they wish to contribute to the project. Think of it as a folder on a remote computer somewhere which contains all the project's files.

###<a name="howdoiusethis"></a>So how do I use this 'repo'?

I'll get to the specific instructions lower down but in broad terms the first thing you do is clone the repository to your local filesystem (i.e. on your own computer). This creates a copy of all the project's files on your own computer.

You are then free to edit, delete and add files to the project as you wish. When you are done editing you then send your changes back to the repo, keeping them in sync.

###<a name="basiccommands"></a>Some basic Git concepts/commands

####git clone

This is used to make a local copy of a Git repo. This is only done once, to initially provide you with a copy of the repo that you can work on.

####origin

The origin repo is the canonical repository for a given project. In the case of **A Wilderness of Dragons** the origin repo is the one hosted on GitHub, not the one on your (or anyone else's) local machine. It is the repository to which all collaborators ultimately submit their work.

####git add

This is used to add any files you have created to the repo. This doesn't upload or sync the files with the origin repo, it just adds them to the list of files that Git tracks.

####git pull

This is used to 'pull' changes down from the origin repo to your local copy. This makes sure that your local repository - the one you actually work on - includes any changes made by others since you last checked. This should always be done before commencing any work on the project.

####git commit

This commits any changes you have made to the files in your local repo. Think of this like saving a file but for multiple files (all the files in the repo). This does not synchronise your repo with the origin repo, it just creates a save point locally.

####git push

This is the command that sends your local changes to the origin repository. So if a commit is 'saving' your work, a 'push' is sending that work in.

####branches

One can create new branches of a project managed by git. What this does is creates an isolated copy of the project which can later be merged back into the main branch. It's generally used for making large changes which may break everything in a safe environment. We won't be using this command in our simple Git interactions, it's included for completeness.

##<a name="howtocollaborate"></a>How to collaborate on A Wilderness of Dragons

###<a name="becomingacollabborator"></a>Becoming a collaborator

Firstly you need to be added to the project as a collaborator if you're not already. This involves [signing up for GitHub](https://github.com/) and then contacting [Simon](mailto:simonjohncook@gmail.com). Tell him your GitHub user name and ask to be added to the project.

If you're *not* a collaborator, you can still clone the repository, work on it and submit changes; they just won't *automatically* be added into the project. This is a perfectly acceptable way to work and will probably result in your getting added as a collaborator. I won't deal with this specifically but the approach is essentially the same, just follow the instructions below.

###<a name="software"></a>Software you will need

In order to interact with a Git repo you will need some software. [GUI (graphical user interface) tools are available](https://git-scm.com/downloads/guis) but instructions here will be for the command-line tools since they are the most simple, powerful and flexible.

Linux (e.g. [Ubuntu](http://www.ubuntu.com/)) and Mac/OSX are best catered-for here since they are both [Unix](http://en.wikipedia.org/wiki/Unix)-based operating systems and are thus well suited to these tools.

(If you are a Windows user with a degree of technical competence you may wish to [install Ubuntu in a Virtual Machine](http://www.wikihow.com/Install-Ubuntu-on-VirtualBox) rather than using the Windows git client).

####<a name="linux"></a>Linux

If you are on Linux simply install `git` through your package manager. On Ubuntu (which I will use as an example since it is the most popular Linux distribution) this would mean using the graphical package manager or simply typing the following into a terminal:

    sudo apt-get install git

####<a name="mac">Apple Mac

On Apple computers running OSX just download and install the [package from this page](http://git-scm.com/download/mac).

####<a name="windows">Microsoft Windows

On Windows download and install the program from [here](https://msysgit.github.io/). To use git you will then run the program (via the start menu) called "Git Bash".

###<a name="bash"></a>Basic Bash commands

When you use Git via the command-line you will be using a [command-line interface](http://en.wikipedia.org/wiki/Command-line_interface) ('shell') called [Bash](http://en.wikipedia.org/wiki/Bash_%28Unix_shell%29). The actual window in which you type is called a 'terminal'.

For the purposes of this article, 'shell', 'terminal' and 'command-line' all mean the same thing - the place where you type commands. When this article says "enter the following command" it means type it into the terminal and then press enter.

In all cases, 'folder' and 'directory' mean the same thing.

In order to navigate within the terminal you will be using Bash commands. Here's a brief list of some of the more useful ones:

####pwd

'Print working directory', i.e. 'tell me where I am'. Entering this command will tell you what folder you are currently inside.

####ls

'List segments'. This command will list files within the current directory. To see what's in a different directory, for example if we wanted to see what was in the folder called 'stuff' which resides in our current directory we would enter:

    ls stuff

####cd

'Change directory'. So, to enter a folder called 'stuff' which resides in the present directory (i.e. it shows up when you enter `ls`) you would enter:

    cd stuff

In order to move back up a level, so to come back out of 'stuff' and into the folder that contains 'stuff' we would enter:

    cd ..

(That's two fullstops/periods/'dots')

####mkdir

This command makes a new folder. So to make a folder called 'stuff' within the present directory we would enter:

    mkdir stuff

###<a name="instructions"></a>Finally the actual instructions!

####Navigate to a folder where you'd like to work

Firstly, open your terminal (This should be straightforward on Linux and OSX. On Windows, run the 'Bash Git' program via the start menu).

Okay, so you know how to navigate around using Bash commands. So, say we're starting off in our home folder (`pwd` to find out), let's cd to our Documents folder as that's where we'd like the AWildernessOfDragons folder to be created (you can choose whatever location you like - this is just an example).

    cd Documents

(note, hitting the 'tab' key will auto-complete directory and file names, so we could do `cd Doc[tab]` to save some key presses)

####Clone the repo

Enter the following command:

    git clone https://github.com/uoou/AWildernessOfDragons.git

This will create a folder called 'AWildernessOfDragons' and populate that folder with all the files currently in the origin repo. It will also initialise your local repository. **This only needs to be done once, not every time you work on the files**.

So let's cd into that folder:

    cd AWildernessOfDragons

(don't forget 'tab': `cd AWil[tab]` will work)

And let's do an ls to prove that the folder is filled with the stuff from the repo:

    ls

Lovely.

####Editing or creating a file

You can now, if you wish, open that location up in your normal file manager. So in Windows you'd open Exlplorer and go to your 'My Documents' folder, then to the place where you issued the clone command. On Linux and OSX you'd go to your home folder.

The files you will be dealing with will all be plaintext ('text' or 'txt') files and you'll need to edit them with a text editor and **not** a word processor such as Microsoft Word.

A suitable text editor for Windows is Notepad++ which can be [downloaded here](https://notepad-plus-plus.org/download/v6.7.8.1.html). On Linux or OSX just use your text editor of choice - again, **NOT** a word processor.

**Okay, so let's create a new blog post**.

Create a new text file (i.e. open your text editor) and put these lines at the very top of the file:


    ---
    title: Whatever title you like
    layout: post
    author: Your name goes here
    ---

That's three dashes, then some information, then three more dashes. The `layout: post` bit must be exactly that. The title can be anything you like. The long-form of your name will be defined elsewhere, the author bit here is simply used to identify you as you, so use the shortest form of your name all in lowercase. So if your full name is "Dr. Paula Vermicelli" you would use `paula`.

Below that, type whatever you like. The format of these posts is [Markdown](http://daringfireball.net/projects/markdown/syntax) which you can learn about if you wish but for now, just typing normally will work fine.

When you are done editing your file, save it in the folder called '_posts' which is inside the 'AWildernessOfDragons' folder and name it like so:

    YYYY-MM-DD-any-title-you-like.md

So for example:

    2015-05-21-my-first-post-paula.md

(If you are using Windows and file extensions are hidden then it's recommended that you [unhide them](http://windows.microsoft.com/en-gb/windows/show-hide-file-name-extensions#show-hide-file-name-extensions=windows-7))

Okay, we've created our file and now we're ready to submit our changes back to the origin repo so that our new post is visible online. The process would be the same for editing files - just open the file you wish to edit in a text editor, make your changes and then save it.

####Committing and pushing our changes

Ok, so back to the terminal.

First make sure you're in the AWildernessOfDragons folder. If you're not, navigate to it.

    pwd

Firstly we'll do a pull, to make sure we have any changes that were made to the origin repo since we started working:

    git pull

Now we want to add any newly created files to the repository, easiest way to do this is to add everything. So we enter:

    git add -A

The -A means 'everything'.

Next we will make a commit, which as mentioned above, is like saving a file, but for the entire repo.

    git commit -m "added a new post"

The `-m "added a new post"` part is the commit message. Change this to something sensible like `-m "fixed typos in somefile.file"` or `-m "fixed formatting in somefile.file"`.

*Now* we're ready to push our changes to the origin repo. So we do:

    git push -u origin gh-pages

This means: push our changes to the origin repo. 'gh-pages' is the branch we are pushing to, there's no need to worry about that for now. This command is always the same.

At this point you will be prompted to enter your GitHub username and password. When you enter your password, no characters will be shown when you type. This is normal and your password *is* being entered.

**And we're done**. If you added or edited a blog post, go to [http://uoou.github.io/AWildernessOfDragons/](http://uoou.github.io/AWildernessOfDragons/) and check that it worked.