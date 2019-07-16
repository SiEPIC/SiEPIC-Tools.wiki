# SiEPIC-Tools – Installation Instructions

## Install KLayout version 0.25 or greater

* http://www.klayout.de/build.html (Windows, Linux, MacOS)

## SiEPIC-Tools - Option 1: Using the KLayout Package Manager (requires internet access)

The Tools are distributed using KLayout's Package Manager.

#### Open KLayout, then menu item Tools | Manage Packages

* Install the **'siepic_tools'** package

* Restart KLayout

* You should see a new menu item, "SiEPIC" with the version number

* Check back periodically in the Package Manager for updates


## SiEPIC-Tools - Option 2: Manually installing SiEPIC tools in KLayout (e.g., with no internet access)

 - Download the archive of SiEPIC-Tools: https://github.com/lukasc-ubc/SiEPIC-Tools/archive/master.zip
 - Unzip the installation ZIP files
 - Copy the files from the klayout_dot_config folder (from the zip file) into your KLayout configuration folder: 
   - On Linux and OSX, this is $HOME/.klayout
   - On OSX, open the program Terminal.App.  Assuming you downloaded the master.zip, type in: cp -r $HOME/Downloads/SiEPIC_EBeam_PDK-master/klayout_dot_config/* $HOME/.klayout/
   - On windows systems, the KLayout configuration folder can be found under C:\Users\YOURUSERNAME\KLayout.  Note: this should place the files in what <a href="http://www.klayout.de/doc/about/macro_editor.html">KLayout's Macro editor</a> calls [Local]; files should **not** go in [Global], which on Windows is the application's installation path, i.e., **don't** put them in C:\Users\YOURUSERNAME\AppData\Roaming\KLayout (64bit)
 - Start KLayout
 - You should:
   - see a top-level menu called “SiEPIC”
   - If you don’t see these, the SiEPIC KLayout files are not correctly installed. Go back to the KLayout configuration installation above.

----------

## SiEPIC-Tools - Option 3: For Contributors

If you are interested in [contributing](Contributing), we have a different method for installing the tools, by [linking the GitHub project to KLayout](Contributing).
