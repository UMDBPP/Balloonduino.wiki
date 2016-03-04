Install the [GitHub desktop application](https://desktop.github.com/), then read the steps below (ignore the command line commands unless you want to use the command line in place of the GUI). On Windows, the GitHub desktop app also installs a pseudo-Bash Git shell, so you don't have to muck about in the strangeness that is the Windows command line.

---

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