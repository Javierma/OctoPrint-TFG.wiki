# OctoPrint for Mac

----

**WARNING**: These installation instructions are not up to date with the current version of OctoPrint and its recommended way of installation. It needs an update desperately. If you run OctoPrint on a Mac and can provide updated instructions that ideally make use of a virtual environment, feel free to edit this page - it's a wiki after all.

----

## Install OctoPrint

1. Install brew with the following command: `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` - This may also install Apple Command line Dev tools if they are not installed already

2. Install python 2.7.x (inc pip): `brew install python`

3. Install setuptools (python package): `curl https://bootstrap.pypa.io/ez_setup.py -o - | python`

4. Install numpy (python package): `sudo pip install numpy`

5. Install pyserial (python package): `sudo pip install pyserial`


## Running OctoPrint

There are two different ways in which to run OctoPrint:

### Mac executable  file

Download here: [OctoPrint Mac app](https://www.dropbox.com/s/5fislp419q702ug/OctoPrint.zip)

### Python mac

1. Start Mac terminal and navigate to the OctoPrint folder (where run file is located)

2. Type the following `/usr/bin/python run.py` - This will start the OctoPrint server

3. Remember you can add args to the command for example: `/usr/bin/python run.py --host=127.0.0.1 --port=8080`

4. Enjoy OctoPrint


## Issues


**1**

Mac executable file only routes to the default IP and port. I am working on an executable that can accept args.

Some users experience an error that is being looked into. It looks like this:

`Traceback (most recent call last):
  File "/Downloads/OctoPrint.app/Contents/Resources/script", line 21, in <module>
    import octoprint
  File "/Downloads/OctoPrint.app/Contents/Resources/src/octoprint/__init__.py", line 4, in <module>
    from octoprint.server import Server
  File "/Downloads/OctoPrint.app/Contents/Resources/src/octoprint/server/__init__.py", line 5, in <module>
    from sockjs.tornado import SockJSRouter
ImportError: No module named sockjs.tornado`

A possible fix for the error above is to run the following from the command line in your local Octoprint Git Repo
> sudo pip install -r requirements.txt

> sudo pip install -r requirements-bbb.txt

> sudo python setup.py install


**2**

Another issue is that you might be getting an error saying 
> No module named AppKit

A possible fix for this is to install PyObjC, which can be a little buggy when it comes to installing. Here is a link to their site which explains different methods to install this.

[http://pythonhosted.org/pyobjc/install.html](http://pythonhosted.org/pyobjc/install.html)


> On OSx 10.8.5 it is possible you may run into some difficulties with the instructions from that page when using the pip and easy_install methods.

You may be able to install pyobjc-core and pyobjc using pip or easy_install (from the above page):
```
  env CC=clang easy_install -U pyobjc-core
  env CC=clang easy_install -U pyobjc
```

However if either fail, you can do the manual install, which is quite easy.

first download and extract:
[pyobjc-core from pypi.python.org](http://pypi.python.org/pypi/pyobjc-core) 
then cd to the folder you extracted it to and run
```
python setup.py install (or upgrade)
```

then download, extract:
[pyobjc-framework-Cocoa from pypi.python.org](http://pypi.python.org/pypi/pyobjc-framework-Cocoa)
then cd to the folder you extracted it to and run
```
python setup.py install (or upgrade)
```

