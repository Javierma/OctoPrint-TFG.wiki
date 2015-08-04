If you encounter an issue with OctoPrint, you are welcome to [submit a bug report](https://github.com/foosel/OctoPrint/issues/new). 

Before you do so for the first time though please take a moment to read the following page *completely*. Thank you! :)

## What should I do before submitting a ticket?

1. **Make sure you are at the right location** -- this is the Github repository of the official version of OctoPrint, which is the 3d 
   print server and corresponding web interface itself. **This is not the Github respository of OctoPi**, which is 
   the preconfigured Raspberry Pi image including OctoPrint among other things - that one can be found 
   [here](https://github.com/guysoft/OctoPi). Please note that while I do have some entries regarding OctoPi in 
   the FAQ, any bugs should be reported in the [proper bug tracker](https://github.com/guysoft/OctoPi/issues) 
   which - again - is not here. **This is also not the Github repository of any OctoPrint Plugins you 
   might have installed** - report any issues with those in their corresponding bug tracker (probably linked to 
   from where you got the plugin in the first place). Finally, **this is also not the right issue tracker if you are running an forked version of OctoPrint** - seek help for such unofficial versions from the people maintaining them instead.
2. **Read the [Contribution Guidelines](https://github.com/foosel/OctoPrint/blob/master/CONTRIBUTING.md)** -- they
   are linked on top of every ticket submission formular and not adhering to them will get your ticket closed 
   directly.
3. **Read the [FAQ](https://github.com/foosel/OctoPrint/wiki/FAQ)** -- the issue you are encountering 
   might already be solved, a workaround might be documented or the issue might not be an issue but intended 
   behaviour.
4. Please make sure to **test out the current version** of OctoPrint to see whether the problem you are 
   encountering still exists. To do this please update your installation of OctoPrint via `git pull && python 
   setup.py install` (OctoPi Users: Please refer to the FAQ for update instructions).

   If you are feeling up to it you might also want to try the current development version of OctoPrint (if you 
   aren't already). To do this please first switch your current branch: `git checkout devel` and then perform an 
   update: `git pull && python setup.py install` (OctoPi Users: Please refer to the FAQ for update instructions).
5. **Uninstall or disable all 3rd party plugins**. Your problem might not be caused by OctoPrint itself but a by misbehaving plugin, in which case it should be reported on the plugin's bug tracker.
6. The problem still exists? Then **look through the [existing tickets](https://github.com/foosel/OctoPrint/issues?state=open) (use the [search](https://github.com/foosel/OctoPrint/search?q=&ref=cmdform&type=Issues))** to check if there already exists a report of the issue you are encountering -- sorting through duplicates of the same issue sometimes causes more work than fixing it. Take the time to filter through possible duplicates and be really sure that your problem definitely is a new one.

Tickets for which it is obvious that these steps have not been followed will be directly closed without further comment.

## What should I include in a ticket?

Your bug report should **always follow this template** - copy and paste it **completely** into your ticket(**!**):

    1. What were you doing?
 
    2. What did you expect to happen?

    3. What happened instead?

    4. Branch & Commit or Version of OctoPrint:

    5. Printer model & used firmware incl. version
       (if applicable - always include if unsure):

    6. Browser and Version of Browser, Operating 
       System running Browser (if applicable - always 
       include if unsure):

    7. Link to octoprint.log on gist.github.com or pastebin.com
       (ALWAYS INCLUDE AND DO NOT TRUNCATE):

    8. Link to contents of terminal tab or serial.log on 
       gist.github.com or pastebin.com (if applicable - always 
       include if unsure or reporting communication issues AND
       DO NOT TRUNCATE):

    9. Link to contents of Javascript console in the browser 
       on gist.github.com or pastebin.com or alternatively a
       screenshot (if applicable - always include if unsure
       or reporting UI issues):

    10. Screenshot(s) showing the problem (if applicable - always
        include if unsure or reporting UI issues):

    I have read the FAQ.

**BE AWARE THAT BUG REPORTS NOT PROVIDING ALL (!) OF THE INFORMATION STATED ABOVE WILL BE CLOSED WITHOUT FURTHER INVESTIGATION!** I'm sorry for that, but it has gotten to a point were the workload caused by running after this information has grown too large to still be manageable.

## Where can I find which branch and commit or version I'm on?

You can find out all of them by taking a look into the lower left corner of the OctoPrint UI:

![Current version and git branch info in OctoPrint's UI](http://i.imgur.com/HyHMlY2.png)

If you don't have access to the UI you can find out that information via the command line as well. Either `./run --version` or `python setup.py version` in OctoPrint's folder will tell you the version of OctoPrint you are running (note: if it doesn't then you are running a version older than 1.1.0, *upgrade now*). A `git branch` in your OctoPrint installation folder will mark the branch you are on with a little *. `git rev-parse HEAD` will tell you the current commit. 

## Where can I find those log files you keep talking about?

OctoPrint by default provides two log outputs, a third one can be enabled if more information is needed. 

One is contained in the **"Terminal" tab** within OctoPrint's UI and is a log of the last 300 lines of communication with the printer. Please copy-paste this somewhere (e.g. http://pastebin.com or http://gist.github.com) and provide a link in your ticket. 

There is also **OctoPrint's application log file**, which is by default located at `~/.octoprint/logs/octoprint.log` on Linux, `%APPDATA%\OctoPrint\logs\octoprint.log` on Windows and `~/Library/Application Support/OctoPrint/logs/octoprint.log` on MacOS. Please copy-paste this to pastebin or gist as well and provide a link in your ticket.

It might happen that you are asked to provide a more **thorough log of the communication with the printer** if you haven't already done so, the `serial.log`. This is not written by default due to performance reasons, but you can enable it in the settings dialog. After enabling that log, please reproduce the problem again (connect to the printer, do whatever triggers it), then copy-paste `~/.octoprint/logs/serial.log` (Windows: `%APPDATA%\OctoPrint\logs\serial.log`, MacOS: `~/Library/Application Support/OctoPrint/logs/serial.log`) to pastebin or gist and provide the link in the ticket.

You might also be asked to provide a log with an increased log level. You can find information on how to do just that in the [docs](http://docs.octoprint.org/en/master/configuration/logging_yaml.html).

## Where can I find my browser's error console?

See [How to open the Javascript Console in different browsers](https://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers)

## History

  * 2015-08-04: Clarified that only tickets for the official OctoPrint version should be directed at this territory's issue tracker.
  * 2015-06-25: Updated for release 1.2.0
  * 2015-04-27: Added a note to disable all 3rd party plugins to test if any observed problems still exist then.
  * 2015-04-24: Updated ticket template, logs should never be truncated.
  * 2015-01-23: Updated ticket template and steps to follow before opening a new issue.
  * 2015-01-26: Clarified that this is the repository of the OctoPrint project, not the one of OctoPi or any plugins.