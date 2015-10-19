----

**Note** Needs some work to make sure instructions are still up to date. Any help welcome.

----

While OctoPrint's intended use case is to be run on low-powered embedded devices with Linux, it is being developed under Windows 7 and therefore also compatible to that.

To install OctoPrint from source under Windows, you'll need to do the following:

1. Install Python 2.7 for 32bit from [here](http://python.org/download/releases/2.7.5/) (choose the "Windows x86 MSI Installer" package).
2. Install [`setuptools`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#setuptools) and [`pip`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pip) as described in [this post on StackOverflow](http://stackoverflow.com/questions/4750806/how-to-install-pip-on-windows). Make sure `pip` is on Windows' `PATH`.
3. Manually install the binary distributions for [`numpy`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy) and [`pyserial`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyserial)
4. Manually install the binary distribution for [`netifaces`](https://pypi.python.org/pypi/netifaces)
5. Acquire OctoPrint's source, either by cloning the Git respository at `https://github.com/foosel/OctoPrint.git` (you can use e.g. [TortoiseGit](https://code.google.com/p/tortoisegit/), [Git for Windows](http://msysgit.github.io/) or [Github for Windows](http://windows.github.com/)) or by downloading the current tarball of either the [`master`](https://github.com/foosel/OctoPrint/archive/master.zip) (for the stable version) or the [`development`](https://github.com/foosel/OctoPrint/archive/devel.zip) branch (for a less stable version including the most recent features being developed). If you are unsure, choose `master`. 
6. Change into OctoPrint's source folder and perform a `python setup.py install` (or if you intend to make changes, `python setup.py develop`)
7. Start OctoPrint simply by executing `octoprint` (or alternatively `python run`).

You can use something like [YawCAM](http://www.yawcam.com/) for similar functionality to MJPEG-Streamer under Windows. Enable the "HTTP" and "Stream" outputs. If you leave the configured ports at their defaults, your webcam configuration section in OctoPrint's config will then have to look like the following:

    webcam:
      stream: http://<your PC's ip or hostname>:8081/video.mjpg
      snapshot: http://localhost:8888/out.jpg

If you also want to be able to use timelapsing, you'll have to obtain a **static** Windows build of FFMPEG. Those can be found [here](http://ffmpeg.zeranoe.com/builds/). Then configure the path to your `ffmpeg.exe`:

    webcam:
      stream: http://<your PC's ip or hostname>:8081/video.mjpg
      snapshot: http://localhost:8888/out.jpg
      ffmpeg: C:\your\path\to\ffmpeg.exe