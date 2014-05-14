----

**Note**: Both the configuration structure for event subscriptions and the payload available on OctoPrint's events has been modified significantly in the `devel` branch. The old configuration format will be automatically migrated to the new one with recent `devel` builds, but you should nevertheless take a look after first startup to make sure everything looks good. 

You can find a documentation of the new payload and placeholder format [below](https://github.com/foosel/OctoPrint/wiki/Available-Events#devel-branch).

----

## Master branch

There are two types of event handlers at the moment:
  * `systemCommandTrigger`: invokes an external (shell) command without waiting for the result
  * `gcodeCommandTrigger`: sends some GCODE to the printer. Separate multiple commands with a comma

### Configuration example

    events:
        systemCommandTrigger:
            enabled: True
            subscriptions:
                - event: Disconnected
                  command: python ~/growl.py -t mygrowlserver -d "Lost connection to printer" -a OctoPrint -i http://raspi/Octoprint_logo.png
                - event: PrintStarted
                  command: python ~/growl.py -t mygrowlserver -d "Starting %(filename)s" -a OctoPrint -i http://raspi/Octoprint_logo.png
                - event: PrintDone
                  command: python ~/growl.py -t mygrowlserver -d "Completed %(filename)s" -a OctoPrint -i http://raspi/Octoprint_logo.png
        gcodeCommandTrigger:
            enabled: True
            subscriptions:
                - event: Connected
                  command: M115,M117 printer connected!,G28

See furthermore [Cookbook: Useful Eventhooks](https://github.com/foosel/OctoPrint/wiki/Cookbook:-Useful-Eventhooks)

### Placeholders

  * `%(data)s`: the data associated with the event (not all events have data, when they do, it's often a filename)
  * `%(filename)s`: filename of the current print (not always the same as data filename), "NO FILE" if not available
  * `%(progress)s`: the progress of the print in percent, 0 if not available
  * `%(currentZ)s`: the current Z position of the head if known, -1 if not available
  * `%(now)s`: the date and time of the event in ISO 8601

### Events

  * `Startup`: the server has started
  * `Connected`: the server has connected to the printer (data is port and baudrate)
  * `Disconnected`: the server has disconnected from the printer
  * `ClientOpen`: a client has connected to the web server
  * `ClientClosed`: a client has disconnected from the web server
  * `PowerOn`: the GCode has turned on the printer power via M80
  * `PowerOff`: the GCode has turned on the printer power via M81
  * `Upload`: a gcode file upload has been uploaded (data is filename)
  * `FileSelected`: a gcode file has been selected for printing (data is filename)
  * `TransferStart`: a gcode file transfer to SD has started (data is filename)
  * `TransferDone`: a gcode file transfer to SD has finished (data is filename)
  * `PrintStarted`: a print has started
  * `PrintFailed`: a print failed
  * `PrintDone`: a print completed successfully
  * `PrintCancelled`: the print has been cancelled via the cancel button
  * `Home`: the head has gone home via G28
  * `ZChange`: the printer's Z-Height has changed (new layer)
  * `Paused`: the print has been paused
  * `Waiting`: the print is paused due to a gcode wait command
  * `Cooling`: the GCode has enabled the platform cooler via M245
  * `Alert`: the GCode has issued a user alert (beep) via M300
  * `Conveyor`: the GCode has enabled the conveyor belt via M240
  * `Eject`: the GCode has enabled the part ejector via M40
  * `CaptureStart`: a timelapse image is starting to be captured  (data is image filename)
  * `CaptureDone`: a timelapse image has completed being captured (data is image filename)
  * `MovieDone`: the timelapse movie is completed (data is movie filename)
  * `EStop`: the GCode has issued a panic stop via M112
  * `Error`: an error has occurred (data is error string)

## Devel Branch

In the current `devel` branch, the payload data has been harmonized, it is now a key-value-map for all events. Additionally, the format of the placeholders in both system command and gcode command triggers has been changed to accommodate for this new format. Last but not least, the way of specifying event hooks has changed, OctoPrint no longer separates hooks into two sections (`gcodeCommandTrigger` and `systemCommandTrigger`) but instead event hooks are now typed to indicate what to do with the `command` contained. 

The following section describes how you must format your event hooks to function properly on the `devel` branch and what data is available for which events.

### Configuration

Event hooks are now contained in a `subscriptions` list located directly under the `events` node. The `command` node has been changed to accept either a single string or a list of strings so that multiple commands can be executed in one go. Each hook now carries an additional node `type` that must be either `gcode` (for commands to be sent to the printer based on the event) or `system` (for commands to be executed on the system OctoPrint is running on).

All event hooks can be disabled completely by settings `event > enabled` to `false`. You can also disable individual hooks by setting the (optional) node `enabled` to `false`, see the example below.

  * `event`: The name of the event to which to subscribe
  * `type`: The type of hook, either `gcode` for sending GCODE to the printer or `system` for executing system commands
  * `command`: Command(s) to execute, may be either a single string or a list of strings
  * `enabled`: Whether this hook is active or not, set this to `false` to individually disable single hooks, defaults to `true` if not available

#### Example

    events:
      enabled: True
      subscriptions:
      - event: Disconnected
        command: python ~/growl.py -t mygrowlserver -d "Lost connection to printer" -a OctoPrint -i http://raspi/Octoprint_logo.png
        type: system
        enabled: false
      - event: PrintStarted
        command: python ~/growl.py -t mygrowlserver -d "Starting {file}" -a OctoPrint -i http://raspi/Octoprint_logo.png
        type: system
      - event: PrintDone
        command: python ~/growl.py -t mygrowlserver -d "Completed {file}" -a OctoPrint -i http://raspi/Octoprint_logo.png
        type: system
      - event: Connected
        command: 
        - M115
        - M117 printer connected!
        - G28
        type: gcode

See furthermore [Cookbook: Useful Eventhooks](https://github.com/foosel/OctoPrint/wiki/Cookbook:-Useful-Eventhooks)

### Placeholders

You can now use the following generic placeholders in your events

  * `{__currentZ}`: the current Z position of the head if known, -1 if not available
  * `{__filename}`: filename of the currently selected file, "NO FILE" if not available
  * `{__progress}`: the progress of the print in percent, 0 if not available
  * `{__data}`: a string representation of the payload
  * `{__now}`: the date and time of the event in ISO 8601

Additionally, all data from the payload can be accessed by its key. Example: If the payload happens to be defined something like this:

  * `file`: the file's name
  * `origin`: the origin of the file, either `local` or `sdcard`

then you'll be able to access the filename via the placeholder `{file}` and the origin via the placeholder `{origin}`.

### Events

  * **Server**
    * `Startup`: the server has started
    * `ClientOpened`: (**changed name!**) a client has connected to the web server. Payload:
      * `remoteAddress`: the remote address (ip) of the client that connected
    * `ClientClosed`: a client has disconnected from the web server

  * **Printer communication**
    * `Connected`: the server has connected to the printer. Payload:
      * `port`: the connected serial port 
      * `baudrate`: the baud rate
    * `Disconnected`: the server has disconnected from the printer
    * `Error`: an error has occurred in the printer communication. Payload:
      * `error`: the error string

  * **File handling**
    * `Upload`: a file has been uploaded. Payload:
      * `file`: the file's name
      * `target`: the target to which the file was uploaded, either `local` or `sdcard`
    * `UpdatedFiles`: a file list was modified. Payload:
      * `type`: the type of file list that was modified, currently only `gcode` is supported here
    * `MetadataAnalysisStarted`: the metadata analysis of a gcode file has started. Payload:
      * `file`: the file's name
    * `MetadataAnalaysisFinished`: the metadata analysis of a gcode file has finished. Payload: 
      * `file`: the file's name
      * `result`: the analysis result -- this is a python object currently only available for internal use
    * `FileSelected`: a gcode file has been selected for printing. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
    * `FileDeselected`: no file is selected any more for printing
    * `TransferStarted`: (**changed name!**) a gcode file transfer to SD has started. Payload:
      * `local`: the file's name as stored locally
      * `remote`: the file's name as stored on SD
    * `TransferDone`: a gcode file transfer to SD has finished. Payload:
      * `local`: the file's name as stored locally
      * `remote`: the file's name as stored on SD
      * `time`: the time it took for the transfer to complete in seconds

  * **Printing**
    * `PrintStarted`: a print has started. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
    * `PrintFailed`: a print failed. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
    * `PrintDone`: a print completed successfully. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
      * `time`: the time needed for the print, in seconds (float)
    * `PrintCancelled`: the print has been cancelled via the cancel button. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
    * `PrintPaused`: the print has been paused. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`
    * `PrintResumed`: the print has been resumed. Payload:
      * `file`: the file's name
      * `origin`: the origin of the file, either `local` or `sdcard`

  * **GCODE processing**
    * `PowerOn`: the GCode has turned on the printer power via M80
    * `PowerOff`: the GCode has turned on the printer power via M81
    * `Home`: the head has gone home via G28
    * `ZChange`: the printer's Z-Height has changed (new layer)
    * `Paused`: the print has been paused
    * `Waiting`: the print is paused due to a gcode wait command
    * `Cooling`: the GCode has enabled the platform cooler via M245
    * `Alert`: the GCode has issued a user alert (beep) via M300
    * `Conveyor`: the GCode has enabled the conveyor belt via M240
    * `Eject`: the GCode has enabled the part ejector via M40
    * `EStop`: the GCode has issued a panic stop via M112

  * **Timelapses**
    * `CaptureStart`: a timelapse image has started to be captured. Payload:
      * `file`: the name of the image file to be saved
    * `CaptureDone`: a timelapse image has completed being captured
      * `file`: the name of the image file that was saved
    * `MovieRendering`: the timelapse movie has started rendering. Payload:
      * `gcode`: the GCODE file for which the timelapse would have been created (only the filename without the path)
      * `movie`: the movie file that is being created (full path)
      * `movie_basename`: the movie file that is being created (only the file name without the path)
    * `MovieDone`: the timelapse movie is completed. Payload:
      * `gcode`: the GCODE file for which the timelapse would have been created (only the filename without the path)
      * `movie`: the movie file that has been created (full path)
      * `movie_basename`: the movie file that has been created (only the file name without the path)
    * `MovieFailed`: there was an error while rendering the timelapse movie
      * `gcode`: the GCODE file for which the timelapse would have been created (only the filename without the path)
      * `movie`: the movie file that would have been created (full path)
      * `movie_basename`: the movie file that would have been created (only the file name without the path)
      * `returncode`: the return code of `ffmpeg` that indicates the error that occurred

  * **Slicing**
    * `SlicingStarted`: the slicing of a file has started. Payload:
      * `stl`: the STL's filename
      * `gcode`: the sliced GCODE's filename
    * `SlicingDone`: the slicing of a file has completed. Payload:
      * `stl`: the STL's filename
      * `gcode`: the sliced GCODE's filename
      * `time`: the time needed for slicing, in seconds (float)
    * `SlicingFailed`: the slicing of a file has failed. Payload:
      * `stl`: the STL's filename
      * `gcode`: the sliced GCODE's filename
      * `reason`: the reason for the slicing having failed
