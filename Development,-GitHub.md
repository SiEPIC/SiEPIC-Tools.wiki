# Overview of various repositories:


## v0.1.x
KLayout 0.24 and older with manual end-user installation, legacy SiEPIC-EBeam-PDK with tools included
* SiEPIC EBeam PDK (master for now): https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK
* later create a branch, e.g., v0.1.10

## v0.2.x
KLayout 0.25 with end-user installation using Packages, legacy SiEPIC-EBeam-PDK with tools included
* SiEPIC EBeam PDK: https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/tree/v0.2.0
* development plan: only bug fixes; end of life: once the OSX of KLayout 0.25 is available, e.g, Feb 2018.

## v0.3.x
KLayout 0.25 with end-user installation using Packages, Brett's restructuring, separated Tools & PDKs
* SiEPIC EBeam PDK: https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/tree/v0.3.0
* SiEPIC Tools: https://github.com/lukasc-ubc/SiEPIC-Tools ("master" branch)

# GitHub for v0.3.x:
Rather than installing using Packages (which makes it read-only), download the files using GitHub Desktop, and create symbolic links to the appropriate folders:
* Install GitHub desktop; log-in with your user account; Clone repository SiEPIC-Tools & SiEPIC-EBeam-PDK
* Select the branch for EBeam: v0.3.x, and for Tools: master.
* Identify the folders for: a) the GitHub files (source) and b) KLayout config folder (destination). 
* Create symbolic links. 
  * On Windows, run "command" (right-click, as administrator): "mklink /d destination source", example:
    * mklink /d C:\Users\lukasc2\KLayout\pymacros\SiEPIC-Tools C:\Users\lukasc2\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\pymacros\SiEPIC-Tools
    * mklink /d C:\Users\lukasc2\KLayout\icons C:\Users\lukasc2\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\icons
    * mklink /d C:\Users\lukasc2\KLayout\python\SiEPIC C:\Users\lukasc2\Documents\GitHub\SiEPIC-Tools\klayout_dot_config\python\SiEPIC
    * mklink /d C:\Users\lukasc2\KLayout\tech\EBeam C:\Users\lukasc2\Documents\GitHub\SiEPIC_EBeam_PDK\klayout_dot_config\tech\EBeam 
    * mklink /d C:\Users\lukasc2\KLayout\tech\GSiP C:\Users\lukasc2\Documents\GitHub\SiEPIC_EBeam_PDK\klayout_dot_config\tech\GSiP 
    * mklink /d C:\Users\lukasc2\KLayout\python\requests C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\requests
    * mklink /d C:\Users\lukasc2\KLayout\python\certifi C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\certifi
    * mklink /d C:\Users\lukasc2\KLayout\python\chardet C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\chardet
    * mklink /d C:\Users\lukasc2\KLayout\python\idna C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\idna
    * mklink /d C:\Users\lukasc2\KLayout\python\numpy C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\numpy
    * mklink /d C:\Users\lukasc2\KLayout\python\urllib3 C:\Users\
lukasc2\Documents\GitHub\SiEPIC-Tools\Windows_Python_packages_for_KLayout\python\urllib3
  * On Linux or OSX, in terminal, use: "ln -s", example:
    * ln -s $HOME/Documents/GitHub/SiEPIC_EBeam_PDK/klayout_dot_config/tech/EBeam $HOME/.klayout/tech/EBeam

# GSiP
* Temporarily (?) in SiEPIC-EBeam-PDK v0.3.0, so that we can test multiple PDKs without having to sync multiple repositories.
* Move to Tools, so that it is installed by default for people who download Tools.
