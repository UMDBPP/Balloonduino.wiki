Install the [GitHub desktop client](https://desktop.github.com/), then read the steps below for what to do in the GUI (ignore the command line commands unless you want to use the Git Shell instead of the GUI)

1. **Clone** the Balloonduino repository to your local workspace (make sure to specify your desired workspace location on your computer) 

* `git clone https://github.com/UMDBPP/Balloonduino.git /path/to/your/workspace/`

2. **Checkout** the specific branch for this issue (this switches your local clone to that branch)

* `git checkout BLD-XXX-Branch-name`

3. Make your changes (using your editor or IDE of choice)

4. **Commit** your changes (wrap them up into an easy list of changes to push) with a message describing your changes

* `git commit -a -m "Here is a description of what I changed"`

5. **Pull** any changes other people have made and then **Push** your own changes to GitHub (the Sync button in the GUI)

* `git pull && git push`