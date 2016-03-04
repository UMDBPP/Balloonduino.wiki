Git is a very easy way for a lot of people to work on the same files at once without conflict and with a detailed history of all changes. 

It works like this: first, you **clone** the remote repository from GitHub to your own computer, which makes a copy of all the files so that you can work with it yourself. Then, you make the changes you want to make to your local copy, hopefully test it and make sure it works, and wrap up all your changes into a packaged difference file called a **commit**, to which you can attach a message and description. Once you've made one or several commits, you can then **push** all the commits you have, which is when your changes travel to the remote repository and are applied for everyone to see. Git will automatically resolve most conflicts and merge changes that anyone else has made in the meantime.

Repositories can have different **branches**, which are separate parallel copies of the repository, usually used for multiple teams to work on separate issues or features. Once these issues / features are fixed / implemented, branches can be **merged** back into the master branch. Common convention when working with Git is to have a **master** branch for the current stable codebase, a **development** branch for the newer features that haven't been fully tested yet, and a multitude of other branches for issues, features, and / or teams.

---

To get started, install the [GitHub desktop application](https://desktop.github.com/), then read the steps below (ignore the command line commands unless you want to use the command line in place of the GUI). On Windows, the GitHub desktop app also installs a pseudo-Bash Git shell, so you don't have to muck about in the strangeness that is the Windows command line.

1. **Clone** the Balloonduino repository to your local workspace (make sure to specify your desired workspace location on your computer)

        git clone https://github.com/UMDBPP/Balloonduino.git /path/to/your/workspace/

2. **Checkout** the specific branch for this issue (this switches your local clone to that branch)

        git checkout BLD-XXX-Branch-name

3. **Make** your changes (using your editor or IDE of choice), then you can run **status** to see all your changes by file

        git status

4. **Commit** your changes (wrap them up into an easy list of changes to push) with a message describing your changes

        git commit -a -m "Here is a description of what I changed"

5. **Pull** any changes or new branches other people have made and then **Push** your own changes to GitHub (Pull and Push are combined into the Sync button in the GUI). Make sure you are on the right branch or you may make unintended changes to someone else's work!

        git pull && git push