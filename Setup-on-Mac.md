# Octoprint for Mac

## Install Octoprint

1. Install brew with the following command: `ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"` - This may also install Apple Command line Dev tools if they are not installed already

2. Install python 2.7.x (inc pip): `brew install python`

3. Install setuptools (python package): `sudo pip install setuptools`

4. Install numpy (python package): `sudo pip install numpy`

5. Install pyserial (python package): `sudo pip install pyserial`


## Running OctoPrint

There are two different ways in which to run Octoprint:

### Mac executable  file

Download here: [Octoprint Mac app](https://www.dropbox.com/s/5fislp419q702ug/OctoPrint.zip)

### Python mac

1. Start Mac terminal and navigate to the Octoprint folder (where run file is located)

2. Navigate to the Octoprint directory in finder and rename `run` to `run.py`

3. Type the following `/usr/bin/python run.py` - This will start the OctoPrint server

5. Remember you can add args to the command for example: `/usr/bin/python run.py --host=127.0.0.1 --port=8080`

6. Enjoy Octoprint


## Issues

Mac executable file only routes to the default IP and port. I am working on an executable that can accept args.