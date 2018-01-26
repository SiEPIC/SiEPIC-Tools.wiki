# SiEPIC-Tools – Installation Instructions

## Using the KLayout 0.25 Package Manager

The Tools are distributed using KLayout's Package Manager.

#### Install KLayout version 0.25 or greater

* http://www.klayout.de/build.html (Windows, Linux)
	
There is a beta version of 0.25.1 (minor bug fixes from 0.25):
	
  * [OSX High Sierra](https://www.dropbox.com/s/yml811tqclhx7a7/klayout-0.25.1-macOS-HighSierra-1-Qt593mp.dmg?dl=1)
		
  * [OSX Yosemite](https://www.dropbox.com/s/ee6qm3f0bn5ub7o/klayout-0.25.1-MacOSX-Yosemite-1-Qt593mp.dmg?dl=1)

  * [Windows 64 bit](https://drive.google.com/open?id=1o7e7MA6AoLjTDAMLN7m7H4GFBhGnwX-r)
	
  * [Windows 64 bit (rar)](https://drive.google.com/file/d/1cwCm0PT25uiLvorI7-nufvDfOhuRHZvh/view?usp=sharing)
	
	
#### Open KLayout, then menu item Tools | Manage Packages

* Install the **'siepic_tools'** package

* Restart KLayout

* You should see a new menu item, "SiEPIC" with the version number

* Check back periodically in the Package Manager for updates


----------
----------
----------


# Overview of various repositories:

## "master" branch and releases "v0.3.x"
KLayout 0.25 with end-user installation using Packages, major restructuring of the scripts including separated Tools & PDKs
* SiEPIC EBeam PDK: https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK ("master" branch)
* SiEPIC Tools: https://github.com/lukasc-ubc/SiEPIC-Tools ("master" branch)

### Installation:
In KLayout 0.25, Tools | Manage Packages, wait for it to load, then select SiEPIC-EBeam-PDK and install it. This will install dependancies including SiEPIC-Tools and extra libraries that don't come pre-installed in Windows (e.g., numpy).

## v0.1.x
KLayout 0.24 and older with manual end-user installation, legacy SiEPIC-EBeam-PDK with tools included
* SiEPIC EBeam PDK (master for now): https://github.com/lukasc-ubc/SiEPIC_EBeam_PDKtree/v0.2.0

# GitHub for v0.3.x:
Rather than installing using Packages (which makes it read-only), download the files using GitHub Desktop, and create symbolic links to the appropriate folders:
* Install GitHub desktop; log-in with your user account; Clone repository SiEPIC-Tools & SiEPIC-EBeam-PDK
* Select the branch for EBeam: v0.3.x, and for Tools: master.
* Identify the folders for: a) the GitHub files (source) and b) KLayout config folder (destination). 
* Create symbolic links. 
  * On Windows, run "command" (right-click, as administrator): "mklink /d destination source", example:
    * mklink /d C:\Users\%username%\KLayout\pymacros\SiEPIC-Tools C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\pymacros\
    * mklink /d C:\Users\%username%\KLayout\icons C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\icons
    * mklink /d C:\Users\%username%\KLayout\python\SiEPIC C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\python\SiEPIC
    * mklink /d C:\Users\%username%\KLayout\python\svgwrite C:\users\%username%\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\python\svgwrite
    * mklink /d C:\Users\%username%\KLayout\tech\EBeam C:\Users\%username%\Documents\GitHub\SiEPIC_EBeam_PDK\klayout_dot_config\tech\EBeam 
    * mklink /d C:\Users\%username%\KLayout\tech\GSiP C:\Users\lukasc2\Documents\GitHub\SiEPIC_EBeam_PDK\klayout_dot_config\tech\GSiP 
    * mklink /d C:\Users\%username%\KLayout\python\requests C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\requests
    * mklink /d C:\Users\%username%\KLayout\python\certifi C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\certifi
    * mklink /d C:\Users\%username%\KLayout\python\chardet C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\chardet
    * mklink /d C:\Users\%username%\KLayout\python\idna C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\idna
    * mklink /d C:\Users\%username%\KLayout\python\numpy C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\numpy
    * mklink /d C:\Users\%username%\KLayout\python\urllib3 C:\Users\%username%\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\urllib3
  * On Linux or OSX, in terminal, use: "ln -s", example:
    * ln -s $HOME/Documents/GitHub/SiEPIC_EBeam_PDK/klayout_dot_config/tech/EBeam $HOME/.klayout/tech/EBeam

