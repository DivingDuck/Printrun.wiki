I try to use in general only the latest actual module versions with Python 3.10.9  
For other operating systems you need to consult requirements.txt and buildinstructions.txt. Check / update to actual module versions (pip list --outdated). Exception is pyglet, this needs to be a version below 2.0 as the actual version (>=2.0) isn't compatible with the 1.x versions. 

Package                  | Version
-------------------------| ---------
altgraph                 | 0.17.3
appdirs                  | 1.4.4
attrs                    | 22.2.0
cairocffi                | 1.4.0
CairoSVG                 | 2.5.2
cffi                     | 1.15.1
colorama                 | 0.4.6
cssselect2               | 0.7.0
Cython                   | 0.29.32
defusedxml               | 0.7.1
distlib                  | 0.3.6
exceptiongroup           | 1.0.4
filelock                 | 3.8.2
future                   | 0.18.2
iniconfig                | 1.1.1
install                  | 1.3.5
lxml                     | 4.9.2
numpy                    | 1.24.0
packaging                | 22.0
pefile                   | 2022.5.30
Pillow                   | 9.3.0
pip                      | 22.3.1
platformdirs             | 2.6.0
pluggy                   | 1.0.0
Polygon3                 | 3.0.9.1
psutil                   | 5.9.4
pycparser                | 2.21
pyglet                   | 1.5.27
pyinstaller              | 5.7.0
pyinstaller-hooks-contrib| 2022.14
pyparsing                | 3.0.9
pypiwin32                | 223
pyreadline               | 2.1
pyserial                 | 3.5
pytest                   | 7.2.0
pywin32                  | 305
pywin32-ctypes           | 0.2.0
setuptools               | 65.6.3
simplejson               | 3.18.0
six                      | 1.16.0
tinycss2                 | 1.2.1
tomli                    | 2.0.1
virtualenv               | 20.17.1
webencodings             | 0.5.1
wheel                    | 0.38.4
wxPython                 | 4.2.0

(Works as well for latest RC8 from Kliment)
Date: 2022-12-21, with Python 3.10, branch testPython3.10