Welcome to the swarm wiki!

Why it is named PonyGE2? Because it was easier for me to makemy swarm code a subpackage in PonyGE2 which is extensively used (and changed) in my project.

# How to install?

## Linux

* `git clone` this repository to the directory of your choice.
* `pip install -r requirements.txt`
* cd src
* python simulation.py

## Windows

* Most importantly, use linux if you can! Windows is really bad system for... anything. If not:
* Ensure you have WSL2! if not:
    * Consider using linux. Please!
    * Enable... Some Windows virtualization thing (you need PoweShell to be run as administrator):
        * dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
        * Restart your machine and hope everything will boot again...
        * To be sure, check whether virtualization is enabled in the BIOS. If you have dualboot, you may fuck up your Linux by enabling it though...
        * Do you really need to use Windows?
    * Install... WSL2 kernel? Dunno why, dunno why it is not by default... Microsoft unable to actually document anything.
        * https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package
    * Open PowerShell again and force WSL 2 as default: 
        * wsl --set-default-version 2
    * wsl --update
    * wsl --shutdown
    * wsl --set-version Ubuntu 2
* Install Ubuntu Windows subsystem for linux and Ubuntu from Microsoft store: 
    ![image](https://github.com/Honza0297/PonyGE2/assets/33093955/77619354-f7d8-4f37-9fd1-3ebf4fa583a0)
* It is important to install "plain" Ubuntu (**not **Ubuntu <version>, e.g. Ubuntu 22.04.3 LTS and similar)
* Open Ubuntu console (type "Ubuntu" to the "Search" on the taskbar). First run of Ubuntu can take a while.
* Set username and password (only for Ubuntu, Windows credentials will be untouched).
* sudo apt-get update
* sudo apt-get upgrade
* git clone this repository
* cd PonyGE2
* pip install -r requirements.txt
* sudo apt-get install -y libgl1-mesa-glx
* sudo apt install -y libxcb*
* sudo apt install -y python3-pyqt5
* cd src
* python3 simulation.py 

## Simulation parameters

To be done

* Default parameters: src/swarm/default_parameters.py
* Parameters file: src/AG_params.txt
