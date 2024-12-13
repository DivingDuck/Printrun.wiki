I try to use in general only the latest actual module versions with Python 3.13.1
Supported Python versions are:
Python | x86 | x64
-------|-----|----
3.8    |  -  |  x 
3.9    |  x  |  x 
3.10   |  x  |  x 
3.11   |  x  |  x
3.12   |  x  |  x
3.13   |  x  |  x
3.13t  |  -  |  -
  
For other operating systems you need to consult requirements.txt and buildinstructions.txt. Check / update to actual module versions (pip list --outdated). Exception are pyglet where actual versions are not compatible with prior versions. pyglet needs to be a version below 2.0 as the actual version >=2.0 will break code.

Package                  |Version
-------------------------|--------
altgraph                 |0.17.4
colorama                 |0.4.6
Cython                   |3.0.11
distlib                  |0.3.9
filelock                 |3.16.1
iniconfig                |2.0.0
lxml                     |5.3.0
numpy                    |2.2.0
packaging                |24.2
pefile                   |2023.2.7
pillow                   |11.0.0
pip                      |24.3.1
platformdirs             |4.3.6
pluggy                   |1.5.0
Polygon3                 |3.0.9.1
psutil                   |6.1.0
puremagic                |1.28
pyglet                   |1.5.30
pyinstaller              |6.11.1
pyinstaller-hooks-contrib|2024.10
pyreadline3              |3.5.4
pyserial                 |3.5
pytest                   |8.3.4
pywin32                  |308
pywin32-ctypes           |0.2.3
setuptools               |75.6.0
simplejson               |3.19.3
six                      |1.17.0
virtualenv               |20.28.0
wheel                    |0.45.1
wxPython                 |4.2.2


Date: 2024-12-12, with Python 3.13.1, Branch PythonSupport3.12_3.13, [PR #1465](https://github.com/kliment/Printrun/pull/1465)