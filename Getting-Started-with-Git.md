Install the [GitHub desktop client](https://desktop.github.com/), then read the steps below for what to do in the GUI (ignore the command line commands unless you want to use the Git Shell instead of the GUI)

**1.** **Clone** the Balloonduino repository to your local workspace (make sure to specify your desired workspace location on your computer) 

**2.** **Checkout** the specific branch for this issue (this switches your local clone to that branch)

**3.** Make your changes (using your editor or IDE of choice)

**4.** **Commit** your changes (wrap them up into an easy list of changes to push) with a message describing your changes

**5.** **Pull** any changes other people have made and then **Push** your own changes to GitHub (the Sync button in the GUI)

`git clone https://github.com/UMDBPP/Balloonduino.git /path/to/your/workspace/`

`git checkout BLD-XXX-Branch-name`

`git commit -a -m "Here is a description of what I changed"`

`git pull && git push`