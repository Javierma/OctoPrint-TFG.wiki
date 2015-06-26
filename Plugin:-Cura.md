The OctoPrint Cura plugin comes bundled with OctoPrint (starting with 1.2.0).

It allows slicing of STL files uploaded to OctoPrint directly via the [CuraEngine](http://github.com/Ultimaker/CuraEngine) **up to and including version 15.04** and supersedes the slicing support integrated into OctoPrint so far.

----

**Note**: The current development version of CuraEngine has changed its calling parameters in such a way that the current implementation of the Cura plugin is not compatible to it. Until the plugin can be updated to be compatible to these changes, please use only CuraEngine versions up to and including 15.04 (or the ``legacy`` branch in the CuraEngine repository).

----

The plugin offers a settings module that allows configuring the path to the CuraEngine executable to use, as well as importing and managing slicing profiles to be used. Please note that the Cura Plugin will use the printer parameters you configured within OctoPrint (meaning bed size and extruder count and offsets) for slicing.

![Cura plugin settings dialog](http://i.imgur.com/yjTpav4l.png)

![Importing an existing Cura profile](http://i.imgur.com/MIBZmQDl.png)

# Installing CuraEngine

You'll need a current build of [CuraEngine](http://github.com/Ultimaker/CuraEngine) in order to be able to use the Cura OctoPrint plugin. You can take this from a full install of [Cura](http://github.com/daid/Cura) (you'll find it in the installation directory) or alternatively compile it yourself. 

If you previously used the [old variant of the Cura integration](https://github.com/foosel/OctoPrint/wiki/Cura-Integration), you probably still have a fully functional binary lying around in the installation folder of the full install of Cura you used then -- just put the path to that in the plugin settings.

## Compiling for Raspbian

----

**Note:** A binary of CuraEngine 14.12 precompiled on Raspbian 2015-01-31 is available [here](http://bit.ly/octopi_cura_engine_1412). Don't forget to make it executable after copying it to your preferred destination on your Pi (suggestion: `/usr/local/bin`) with `chmod +x cura_engine`. Use at your own risk.

----

You'll need to install a new version of gcc and g++ and patch CuraEngine's Makefile (see [this post](http://umforum.ultimaker.com/index.php?/topic/5943-recent-build-of-curaengine-wont-compile-on-raspberry-pi/#entry58539)) in order for the compilation to work on current Raspbian builds (e.g. OctoPi):

    sudo apt-get -y install gcc-4.7 g++-4.7
    git clone -b legacy https://github.com/Ultimaker/CuraEngine.git
    cd CuraEngine
    wget http://bit.ly/curaengine_makefile_patch -O CuraEngine.patch
    patch < CuraEngine.patch
    make CXX=g++-4.7

After this has completed, you'll find your shiny new build of CuraEngine in the `build` folder (full path for above example: `~/CuraEngine/build/CuraEngine`).

----

**Note**: If you are having issues getting gcc and g++ to update, you can also follow the instructions set out in the [pre-1.2 OctoPrint instructions](https://github.com/foosel/OctoPrint/wiki/Cura-Integration) using the Jesse stream. Once you get to the point in the old instructions where you can successfully run "Make", resume with the rest of the steps above.

----

# Configuring the plugin

The Cura plugin needs to be configured with the full path to your copy of the CuraEngine executable that it's supposed to use. You can do this either via the Cura plugin settings dialog or by manually configuring the path to the executable via ``config.yaml``, example:

    plugins:
      cura:
        cura_engine: /path/to/CuraEngine

# Source code

The source of the Cura plugin is bundled with OctoPrint and can be found in its source repository under ``src/octoprint/plugins/cura``.