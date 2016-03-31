##What Is Git?

Git is a very easy way for a lot of people to work on the same files at once without conflict and with a detailed history of all changes. It is designed to let multiple developers work on separate issues or features simultaneously for the same project. Git is organized into a hierarchy of **repositories** (individual coding projects) and **branches** (separate versions of the same project). A similar example of this concept would be Microsoft's SharePoint software.

The workflow is relatively simple: first, you **clone** the remote repository from GitHub, which makes a local copy of all the files and version history on your own computer. Then, you make the changes you want to make to your local copy, and wrap up all your changes into a packaged difference file called a **commit**, to which you can attach a message describing what you've changed. Once you've made one (or several) commits, you can then **push** all the commits to GitHub, which is when your changes travel back to the remote repository and are applied for everyone to see. Git will automatically resolve most conflicts with changes that other people have made in the meantime, even multiple changes to the same file.

Repositories can have different **branches**. Branches are separate parallel instances of the code, used to keep track of separate issues or features. Each branch is made up of a distinct set of changes from the master files, which when looked at together make up the specific issue or feature that the branch represents. In Git, you **checkout** a branch to switch your local files to its specific changes. Once these issues or features are implemented, branches can be **merged** back together, folding all the changes made since they were split and combining their files. Common convention when working with Git is to have a **master** branch, the current stable codebase for the users, a **development** branch, for all the newly developed changes or features that haven't been fully tested yet, and a multitude of other branches for individual issues and features where all the actual work is done.

---

##Getting Started

Install the [GitHub Desktop application](https://desktop.github.com/), then read the steps below. GitHub Desktop installs a GUI (graphical user interface) for using Git, as well as a command line application for more traditional Git use with commands. Below each step is a code box with the relevant command. It is not necessary to know or use these commands if you use the GUI, but it helps to understand the traditional Git interface in case you need to perform more advanced Git actions like conflict resolution or rebasing. On Windows, the GitHub desktop app also installs a simple Bash shell, so these commands will work there as well.

1. **Clone** the Balloonduino repository to your local workspace (make sure to specify your desired workspace location on your computer).

Command Line Option:

        git clone https://github.com/UMDBPP/Balloonduino.git /path/to/your/workspace/

2. Get to know the **branch**es for the repository you just cloned, and figure out which one you want to work on

Command Line Option:

        git branch -a

2. **Checkout** the branch you want to work on (this switches your local files to that branch)

Command Line Option:

        git checkout branch-name

3. After you make your changes (using your editor or IDE of choice), check the **status** of your changed files, and make sure you haven't made any unintended changes

Command Line Option:

        git status

4. **Commit** your changes (wrap them up into an easy delta) with a descriptive message

Command Line Option:

        git commit -a -m "Here is a description of what I changed"

5. **Pull** any changes or new branches other people have made and then **push** your own changes to GitHub (these are combined into the Sync button in the GUI). Make sure you are on the right branch or you may make unintentional changes to someone else's work!

Command Line Option:

        git pull && git push