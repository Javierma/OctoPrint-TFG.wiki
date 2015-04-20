The OctoPrint Cura plugin comes bundled with OctoPrint (starting with the current `devel` branch, which adds plugin support).

It allows slicing of STL files uploaded to OctoPrint directly via the [CuraEngine](http://github.com/Ultimaker/CuraEngine) and supersedes the slicing support integrated into OctoPrint so far.

The plugin offers a settings module that allows configuring the path to the CuraEngine executable to use, as well as importing and managing slicing profiles to be used. Please note that the Cura Plugin will use the printer parameters you configured within OctoPrint (meaning bed size and extruder count and offsets) for slicing.

![Cura plugin settings dialog](http://i.imgur.com/yjTpav4l.png)

![Importing an existing Cura profile](http://i.imgur.com/MIBZmQDl.png)

# Installing CuraEngine

You'll need a current build of [CuraEngine](http://github.com/Ultimaker/CuraEngine) in order to be able to use the Cura OctoPrint plugin. You can take this from a full install of [Cura](http://github.com/daid/Cura) (you'll find it in the installation directory) or alternatively compile it yourself. 

## Compiling for Raspbian

---

**Note:** A binary of CuraEngine precompiled on Raspbian 2015-01-31 is available [here](https://drive.google.com/folderview?id=0ByuNfeP3KbSsdjZDV1Q1OU5SNEE&usp=sharing). Don't forget to make it executable after copying it to your prefered destination on your Pi (suggestiong: `/usr/local/bin`) with `chmod +x cura_engine`. Use at your own risk.

---

You'll need to install a new version of gcc and g++ and patch CuraEngine's Makefile (see [this post](http://umforum.ultimaker.com/index.php?/topic/5943-recent-build-of-curaengine-wont-compile-on-raspberry-pi/#entry58539)) in order for the compilation to work on current Raspbian builds (e.g. OctoPi):

    sudo apt-get -y install gcc-4.7 g++-4.7
    git clone https://github.com/Ultimaker/CuraEngine.git
    cd CuraEngine
    wget http://bit.ly/curaengine_makefile_patch -O CuraEngine.patch
    patch < CuraEngine.patch
    make CXX=g++-4.7

After this has completed, you'll find your shiny new build of CuraEngine in the `build` folder (full path for above example: `~/CuraEngine/build/CuraEngine`).

# Configuring the plugin

The Cura plugin needs to be configured with the full path to your copy of the CuraEngine executable that it's supposed to use. You can do this either via the Cura plugin settings dialog or by manually configuring the path to the executable via ``config.yaml``, example:

    plugins:
      cura:
        cura_engine: /path/to/CuraEngine

# Source code

The source of the Cura plugin is bundled with OctoPrint (currently [develonly]) and can be found in its source repository under ``src/octoprint/plugins/cura``.