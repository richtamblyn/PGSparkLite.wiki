# Prerequisites

* Windows 10 (x64) PC
* Bluetooth Hardware or USB Dongle

# Install dependencies

* Install Python for Windows - https://www.python.org/downloads/windows/

* Install Git - https://git-scm.com/downloads

* Install Visual Studio Build Tools 2017 - https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15
    - Start the Visual Studio installer, click 'Continue' when prompted
    - Tick 'Visual C++ Build Tools' and click the button at the bottom to install. This may take several minutes.
* Once installed, open the Start menu and under the 'Visual Studio 2017' folder, click 'x64 Native Tools Command Prompt'
* In the command prompt window, enter the following

```
cd %USERPROFILE%
git clone https://github.com/pybluez/pybluez
cd pybluez
python setup.py install
```

* If all goes well you should see a message similar to below;

```
Installed c:\users\richt\appdata\local\programs\python\python39\lib\site-packages\pybluez-0.30-py3.9-win-amd64.egg
Processing dependencies for PyBluez==0.30
Finished processing dependencies for PyBluez==0.30
```

# Install PGSparkLite

* In the same command window, enter the following commands to install PGSparkLite;

```
cd %USERPROFILE%
git clone https://github.com/richtamblyn/PGSparkLite
cd PGSparkLite
pip3 install -r requirements.txt
```

* The Pip package manager will now install the required libraries, this may take a minute.

# Running PGSparkLite

* Once installed, the PGSparkLite server can be run using the following command;

```
%USERPROFILE%\PGSparkLite\pgsparklite.bat
```