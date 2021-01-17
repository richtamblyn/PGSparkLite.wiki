# WORK IN PROGRESS - NOT PROVEN TO WORK YET

# Prerequisites
* Windows 10 PC
* 5GB free disk space (Used by all the dependencies!)
* Built-in Bluetooth hardware or Bluetooth USB Dongle

# System dependencies

* Download and install git - https://git-scm.com/downloads
* Download and install Python 3 - https://www.python.org/downloads/windows/
* Download and install Build Tools for Visual Studio 2017 - https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15
    - Run the Installer 
    - Select Visual C++ build tools and Universal Windows Platform Development tools
    - Click Install

# Setup the Python environment

* Open a Command Prompt window
* Execute the following commands to upgrade the Pip package manager;

```
python -m pip install --upgrade pip
pip3 install --upgrade setuptools
```

# Download and install PGSparkLite

* Execute the following commands. By default this will put the PGSparkLite code in your User directory;

```
cd %userprofile%
git clone https://github.com/richtamblyn/PGSparkLite
cd PGSparkLite
pip3 install -r requirements.txt
```
