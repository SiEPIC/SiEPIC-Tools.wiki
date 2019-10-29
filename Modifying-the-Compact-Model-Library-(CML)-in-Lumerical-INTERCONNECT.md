# Installing the CML

- SiEPIC-Tools provides an automated installation of a CML. This installs the CML included in the active technology / PDK in Lumerical INTERCONNECT in the "Design kits" category. This CML is read-only. The following dialog informs the user on where the CML will be located:

![KLayout SiEPIC-tools CML installer](https://github.com/lukasc-ubc/SiEPIC-Tools/blob/master/Documentation/img/CML_install1.png)


# Modifying the CML

- If the CML is not encrypted, you can edit it. 

In KLayout, make a note of the Install location, e.g. /Users/lukasc/.klayout/Lumerical_CMLs.

In INTERCONNECT, in the Element Library, right-click on Custom, and select "Redirect", and navigate to the above Install location.  After selecting it, the Custom folder will show all the CMLs installed by KLayout.

![INTERCONNECT CML Custom redirect](https://github.com/lukasc-ubc/SiEPIC-Tools/blob/master/Documentation/img/CML_install2.png)


On Mac OSX, when you click on "redirect", you will be presented a file dialog. You need to find the above Install location. Note that the .klayout folder is hidden; you can view hidden files by pressing Shift+Command+.