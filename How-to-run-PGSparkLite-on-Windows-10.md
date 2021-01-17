# WORK IN PROGRESS - NOT PROVEN TO WORK YET

# Prerequisites
* Windows 10 PC
* Built-in Bluetooth hardware or Bluetooth USB Dongle

# System dependencies

* Install git - https://git-scm.com/downloads
* Install Python 3 - https://www.python.org/downloads/windows/


* Install Windows Platform SDK - https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/

# Download and install PGSparkLite

* Open a command window
* Upgrade Pip
```
python -m pip install --upgrade pip
```
* Execute the following commands, by default this will put the PGSparkLite code in your User directory;

```
cd %userprofile%
git clone https://github.com/richtamblyn/PGSparkLite
cd PGSparkLite
pip3 install --upgrade setuptools
pip3 install -r requirements.txt
```
