Welcome to the swarm wiki!

Why it is named PonyGE2? Because it was easier for me to makemy swarm code a subpackage in PonyGE2 which is extensively used (and changed) in my project.

# How to install?

## Linux

* `git clone` this repository to the directory of your choice.
* `pip install -r requirements.txt`
* cd src
* python simulation.py

## Windows

* Most importantly, use linux if you can! If not:
* Install Windows subsystem for linux and Ubuntu from Microsoft store: 
    ![image](https://github.com/Honza0297/PonyGE2/assets/33093955/77619354-f7d8-4f37-9fd1-3ebf4fa583a0)
* Open Ubuntu console (type "Ubuntu" to the "Search" on the taskbar). First run of Ubuntu can take a while.
* Set username and password (only for Ubuntu, Windows credentials will be untouched).
* sudo apt-get update
* git clone this repository
* cd PonyGE2
* python3 -m venv venv
* source venv/bin/activate
* pip install -r requirements.txt
* sudo apt-get install -y libgl1-mesa*
* sudo apt-get install libxcb*
* sudo apt install -y python3-pyqt5
* cd src
* python3 simulation.py 

## Simulation parameters

To be done

* Default parameters: src/swarm/default_parameters.py
* Parameters file: src/AG_params.txt
