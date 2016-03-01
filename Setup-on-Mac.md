# OctoPrint for Mac

----

**Note**: These installation instructions are based on the steps I (@foosel) took in order to get OctoPrint up and running on a MacMini running OS X 10.9.5. I'm an absolute beginner when it comes to Macs (I'm at home on Linux and Windows), so please improve on these instructions where necessary - this is a wiki anyone with a Github account can edit, so please, contribute!

The old instructions can still be found [in the history of this page](https://github.com/foosel/OctoPrint/wiki/Setup-on-Mac/382a8c16fea6823c3a2ce61dba5b5c7c70833690) but were very much outdated by now.

----

## Preparation
_must be performed with a user with Administrative priveleges_

  * `xcode-select --install`
  * `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`
  * `sudo xcodebuild` (This might not be necessary if you already accepted the XCode license in the past)
  * `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  * `brew install python`
  * `pip install virtualenv`

## Installation

  * `git clone https://github.com/foosel/OctoPrint.git`
  * `cd OctoPrint`
  * `virtualenv venv`
  * `source venv/bin/activate`
  * `pip install -U pyobjc`
  * `pip install -U pyobjc-core`
  * `python setup.py install`

## Running

From your OctoPrint checkout folder:

  * `source venv/bin/activate`
  * `octoprint`

or

    path/to/OctoPrint/venv/bin/octoprint