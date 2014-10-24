If you encounter an issue with OctoPrint, you are welcome to [submit a bug report](https://github.com/foosel/OctoPrint/issues/new). 

Before you do so for the first time though please take a moment to read the following page *completely*. Thank you! :)

## What should I do before submitting a ticket?

First take a look into the [FAQ](https://github.com/foosel/OctoPrint/wiki/FAQ) -- the issue you are encountering might already be solved or a workaround might be documented.

Please make sure to **test out the current version** of OctoPrint to see whether the problem you are encountering still exists. To do this please update your installation of OctoPrint via `git pull && python setup.py install`.

If you are feeling up to it you might also want to try the current development version of OctoPrint (if you aren't already). To do this please first switch your current branch: `git checkout devel` and then perform an update: `git pull && python setup.py install`.

The problem still exists? Then please first **look through** the [existing tickets](https://github.com/foosel/OctoPrint/issues?state=open) (use the [search](https://github.com/foosel/OctoPrint/search?q=&ref=cmdform&type=Issues)) if there already exists a report of the issue you are encountering -- sorting through duplicates of the same issue sometimes causes more work than fixing it.

## What should I include in a ticket?

Your bug report should **always follow this template**:

    1. What were you doing?
 
    2. What did you expect to happen?

    3. What happened instead?

    4. Branch & Commit or Version:

    5. Printer model & used firmware incl. version

    6. Link to octoprint.log on gist.github.com or pastebin.com:

    7. Link to contents of terminal tab on gist.github.com or pastebin.com:

Your bug report should include **what you were doing** in the software when you encountered it, **what you were expecting** to happen and **what happened instead**.

In most cases it will also be necessary to take a look at a log of what happened on your end (if you are unsure if that might be relevant, please include a log nevertheless). A description of where you can find the two most important logs to please **always include** and an optional third one you may include right from the beginning to make things easier can be found below.

**TO VERIFY THAT YOU'VE READ THIS** you also need to add the phrase "I love cookies" somewhere in the ticket -- yes, I'm serious.

**BE AWARE THAT BUG REPORTS NOT PROVIDING ALL OF THE INFORMATION STATED ABOVE WILL BE CLOSED WITHOUT FURTHER INVESTIGATION!** I'm sorry for that, but it has gotten to a point were the workload caused by running after this information has grown too large to still be manageable.

## Where can I find which branch and commit or version I'm on?

You can find out all of them by taking a look into the lower left corner of the OctoPrint UI:

![Current git branch and commit or version info in OctoPrint's UI](http://i.imgur.com/HVzH1PN.png)

If you don't have access to the UI you can find out that information via the command line as well. Either `./run --version` or `python setup.py version` in OctoPrint's folder will tell you the version of OctoPrint you are running (note: if it doesn't then you are running a version older than 1.1.0, *please upgrade*). A `git branch` in your OctoPrint installation folder will mark the branch you are on with a little *. `git rev-parse HEAD` will tell you the current commit. 

## Where can I find those log files you keep talking about?

OctoPrint by default provides two log outputs, a third one can be enabled if more information is needed. 

One is contained in the **"Terminal" tab** within OctoPrint's UI and is a log of the last 300 lines of communication with the printer. Please copy-paste this somewhere (e.g. http://pastebin.com or http://gist.github.com) and provide a link in your ticket. 

There is also **OctoPrint's application log file**, which is by default located at `~/.octoprint/logs/octoprint.log` on Linux, `%APPDATA%\OctoPrint\logs\octoprint.log` on Windows and `~/Library/Application Support/OctoPrint/logs/octoprint.log` on MacOS. Please copy-paste this to pastebin or gist as well and provide a link in your ticket.

It might happen that you are asked to provide a more **thorough log of the communication with the printer** if you haven't already done so, the `serial.log`. This is not written by default due to performance reasons, but you can enable it in the settings dialog. After enabling that log, please reproduce the problem again (connect to the printer, do whatever triggers it), then copy-paste `~/.octoprint/logs/serial.log` (Windows: `%APPDATA%\OctoPrint\logs\serial.log`, MacOS: `~/Library/Application Support/OctoPrint/logs/serial.log`) to pastebin or gist and provide the link in the ticket.

[develonly] You might also be asked to provide a log with an increased log level. You can find information on how to do just that in the [Configuration wiki node](https://github.com/foosel/OctoPrint/wiki/Configuration#configuring-the-amount-of-logging-that-takes-place-loggingyaml).