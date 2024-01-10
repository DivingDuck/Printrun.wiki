I try to use in general only the latest actual module versions with Python 3.10.11
Supported Python versions are:
Python | x86 | x64
-------|-----|----
3.8    |  -  |  x 
3.9    |  x  |  x 
3.10   |  x  |  x 
3.11   |  x  |  x 
  
For other operating systems you need to consult requirements.txt and buildinstructions.txt. Check / update to actual module versions (pip list --outdated). Exception are pyglet and pillow where actual versions are not compatible with prior versions. pyglet needs to be a version below 2.0 as the actual version >=2.0 will break code. Same for pillow, need to be below 10.0 as this version and newer do not support x86 builds (9.5.0 is preferred version).

Package                  |Version
-------------------------|--------
altgraph                 |0.17.4
appdirs                  |1.4.4
colorama                 |0.4.6
Cython                   |3.0.7
distlib                  |0.3.8
exceptiongroup           |1.2.0
filelock                 |3.13.1
iniconfig                |2.0.0
lxml                     |5.1.0
numpy                    |1.26.3
packaging                |23.2
pefile                   |2023.2.7
Pillow                   |9.5.0
pip                      |23.3.2
platformdirs             |4.1.0
pluggy                   |1.3.0
Polygon3                 |3.0.9.1
psutil                   |5.9.7
pyglet                   |1.5.27
pyinstaller              |6.3.0
pyinstaller-hooks-contrib|2023.12
pypiwin32                |223
pyreadline3              |3.4.1
pyserial                 |3.5
pytest                   |7.4.4
pywin32                  |306
pywin32-ctypes           |0.2.2
setuptools               |69.0.3
simplejson               |3.19.2
six                      |1.16.0
tomli                    |2.0.1
virtualenv               |20.25.0
wheel                    |0.42.0
wxPython                 |4.2.1

(Works as well for latest source code from Kliment) as soon as [#1400](https://github.com/kliment/Printrun/pull/1400) is implemented. 
Date: 2024-01-10, with Python 3.10, branch rm_cairosvg