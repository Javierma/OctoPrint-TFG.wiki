The Software Update plugin comes bundled with OctoPrint (starting with the current devel branch, which adds plugin support).

It allows receiving notifications about new releases of OctoPrint or installed plugins which registered with it and also applying the found updates.

![Update notification](http://i.imgur.com/jCiId9A.png)

![Overview of current versions](http://i.imgur.com/Jj0tiUX.png)

![Configuration dialog for plugin settings](http://i.imgur.com/Z5RP8xK.png)

![Update in progress](http://i.imgur.com/VYtcyrH.png)

![Automatic restart after update](http://i.imgur.com/53RR2xW.png)

## Configuring the Plugin

``` yaml
plugins:
  softwareupdate:
    # the time-to-live of the version cache, in minutes
    cache_ttl: 60

    # command to restart OctoPrint (no automatic restart if unset)
    octoprint_restart_command: sudo service octoprint restart

    # command to reboot OctoPrint's host (no automatic reboot if unset)
    environment_restart_command: sudo shutdown -r now

    # configured version check and update methods
    checks:
      # "octoprint" is reserved for OctoPrint
      octoprint:
        # this defines an version check that will check against releases
        # published on OctoPrint's Github repository and an update method
        # utilizing an (included) update script that will be run on 
        # OctoPrint's checkout folder
        type: github_release
        user: foosel
        repo: OctoPrint
        update_script: '{python} "/path/to/octoprint-update.py" --python="{python}" "{folder}" "{target}"'
        update_folder: /path/to/octoprint/checkout/folder

      # further checks may be define here
```

### Version checks

  * ``github_release``: Checks against releases published on Github. ``user`` and ``repo`` of the repository to check need to be specified.
  * ``github_commit``: Checks against commits pushed to Github. ``user`` and ``repo`` of the repository to check need to be specified. A ``branch`` to check that differs from ``master`` may be specified as well.
  * ``git_commit``: Checks a git repository at a ``checkout_folder`` (which also needs to be specified) for new commits on its configured remote.
  * ``command_line``: Uses the provided script to determine whether an update is available. The script is expected to return a ``0`` return code if an update is available and to return the display name of the available version as the final and optionally the display name of the current version as the next to final line on stdout.
  * ``python_checker``: Can only be specified by plugins through the [hook](#Hook-octoprintpluginsoftwareupdatecheck_config"). A python callable which returns version information and whether the current version is up-to-date or not, see below for details.

### Update methods

  * ``pip``: An URL to provide to ``pip install`` in order to perform the update. May contain a placeholder ``{target}`` which will be the most recent version specifier as retrieved from the update check.
  * ``update_script``: A script to execute in order to perform the update. May contain placeholders ``{target}`` (for the most recent version specified as retrieved from the update check), ``{folder}`` for the working directory of the script and ``{python}`` for the python executable OctoPrint is running under. The working directory must be specified either by an ``update_folder`` setting or if the ``git_commit`` check is used its ``checkout_folder`` setting.
  * ``python_updater``: Can only be specified by plugins through the [hook](#Hook-octoprintpluginsoftwareupdatecheck_config"). A python callable which performs the update, see below for details.

### Common configuration patterns

Plugin installed via pip and hosted on Github under ``https://github.com/someUser/OctoPrint-SomePlugin``, only releases should be tracked:

``` yaml
plugins:
  softwareupdate:
    checks:
      some_plugin:
        type: github_release
        user: someUser
        repo: OctoPrint-SomePlugin
        pip: 'https://github.com/someUser/OctoPrint-SomePlugin/archive/{target}.zip' 
```

The same, but tracking all commits pushed to branch `devel` (thus allowing "bleeding edge" updates):

``` yaml
plugins:
  softwareupdate:
    checks:
      some_plugin:
        type: github_commit
        user: someUser
        repo: OctoPrint-SomePlugin
        branch: devel
        pip: 'https://github.com/someUser/OctoPrint-SomePlugin/archive/{target}.zip' 
```

Example for a setup that allows "bleeding edge" updates of OctoPrint under OctoPi (the `update_script` gets configured correctly automatically by the plugin itself):

``` yaml
plugins:
  softwareupdate:
    checks:
      octoprint:
        type: github_commit
        user: foosel
        repo: OctoPrint
        branch: devel
        update_folder: /home/pi/OctoPrint
```

## Hook "octoprint.plugin.softwareupdate.check_config"

TODO

## Source Code

The source of the Software Update plugin is bundled with OctoPrint (currently [develonly]) and can be found in its source repository under `src/octoprint/plugins/softwareupdate`.