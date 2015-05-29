The OctoPrint Plugin Manager comes bundled with OctoPrint (starting with the current devel branch, which adds plugin support).

It allows management of installed plugins (listing, enabling, disabling and uninstalling) and installing new plugins from the official [OctoPrint Plugin Repository](http://plugins.octoprint.org), web addresses or uploaded file archives.

![OctoPrint Plugin Manager](http://i.imgur.com/uoUGh3M.png)

![Dialog for installing new plugins](http://i.imgur.com/wv7eJsT.png)

![Filter options for the repository browser](http://i.imgur.com/RSd0U9S.png)

## Configuring the Plugin

The Plugin Manager plugin only has two configuration settings which normally won't have to be touched. Hence they are currently only adjustable through manually editing the ``config.yaml`` file.

    plugins:
      pluginmanager:
        # The URL of the repository index to use
        repository: http://plugins.octoprint.org/plugins.json

        # Path to pip for installing and uninstalling plugins, if not set (default)
        # this will be set based on the python process OctoPrint is running under.
        # If OctoPrint is not installed under an environment where it can install
        # packages via pip (e.g. it was initially installed with ``sudo``), this setting
        # can be used to change the command used for running pip 
        # (e.g. to ``sudo /usr/bin/pip`` if the necessary rights are set for this to work)
        pip: /path/to/pip

## Source Code

The source of the Plugin Manager is bundled with OctoPrint (currently [develonly]) and can be found in its source repository under ``src/octoprint/plugins/pluginmanager``.