
This document describes how to run Mentor Calibre from KLayout.

Required: ssh installed on the system.  [[Windows only] Install Cygwin to get ssh tools installed](SSH_Windows.md)


# Part I: Passwordless Login Procedure 

**1.** Open the command terminal (cmd)

**2.**	Execute the following commands

    ssh-keygen -t rsa

Hit enter three times, so the default name is used and no password is created.

**3.** Then enter

on Windows: 

    cd C:%HOMEPATH% 
    mkdir .ssh
    cd .ssh 

on Linux or OSX:

    cd ~/.ssh

**4.**	Execute the following commands, **replacing “user@ip” with the username and IP of the Calibre server**

> cat id_rsa.pub | ssh user@ip "cat >> ~/.ssh/authorized_keys"

**5.** You will have to enter a password this time

**6.** Close the shell, passwordless login should now be working!

# Part II: Creating a Config File for KLayout

**1.** Open the command terminal as administrator and execute the following command

    touch C:%HOMEPATH%\\.ssh\\config


**2.**	Navigate to the above directory, open the generated config file above with any text editor.

**3.**  Enter the following configurations in the opened blank config file:

    Host          drc
    Hostname      **HOSTNAME**
    Port          22
    IdentityFile  C:\Users\\**LOCAL_USERNAME**\\.ssh\id_rsa
    User          **USERNAME_onSERVER**

**4.** Make sure to replace the **HOSTNAME**, **LOCAL_USERNAME**, and the ** USERNAME_on_SERVER ** fields in the above file with the appropriate hostname and user.

**5.** Save and close. KLayout can now find the configuration with the name “drc” for Calibre!

**6.** Verify it works in the terminal:

    ssh drc

This should get you logged in to the remote machine immediately, without asking for a password.


# Part III: Running Calibre from KLayout

Requirement: 

* passwordless ssh to server "drc" working


## Configuration file: CALIBRE.xml

Each technology will require a configuration file, as follows:

* remote_calibre_script: e.g., /CMC/scripts/mentor.calibre.2013.2_18.13.csh

	* This configures the Calibre tool paths and license
	

* remote_pdk_location: e.g., /CMC/kits/SiEPIC_IME_Active.2017.09/SiEPIC_IME_PDK

	* location of the PDK on the server

* remote_calibre_rule_deck_main_file: e.g., calibre_rule_decks/CMC_SiEPIC_IMESP.drc.cal

	* rules file, relative to "remote_pdk_location"

* remote_additional_commands: e.g., setenv SIEPIC_IME_PDK /CMC/kits/SiEPIC_IME_Active.2017.09/SiEPIC_IME_PDK

	* additional environment variables that may be required for the rule file
	
	
## Running Calibre

* Create a GDS layout, including floorplan layer and components
* ensure that the correct technology is active
* Hotkey "c", or menu SiEPIC | Verification | Remote Calibre DRC
* if working, the errors will be displayed in a dialog.

