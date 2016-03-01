Install the [GitHub desktop client](https://desktop.github.com/), then read the steps below for what to do in the GUI (ignore the command line commands unless you want to use the Git Shell part of the GitHub Desktop Client)

**Clone** the Balloonduino repository to your local workspace (make sure to specify your workspace location on your computer)

`git clone https://github.com/UMDBPP/Balloonduino.git /path/to/your/workspace/`

**Checkout** the specific branch for this issue (this switches your local clone to that branch)

`git checkout BLD-XXX-Branch-name`

Make your changes (using your editor or IDE of choice)

**Commit** your changes (wrap them up into an easy list of changes to push)

`git commit -a -m "Here is a description of what I changed"`

**Push** your changes

`git push`