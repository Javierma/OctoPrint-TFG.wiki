----

**Note**: Both the configuration structure for event subscriptions and the payload available on OctoPrint's events has been modified significantly with release of OctoPrint 1.1.0. The old configuration format will be automatically migrated to the new one.

You can find a documentation of the new payload and placeholder format [on docs.octoprint.org](http://docs.octoprint.org/en/master/events/index.html).

The below information is only provided for OctoPrint versions < 1.1.0 (e.g. as delivered with OctoPi 0.9.0).

----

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

