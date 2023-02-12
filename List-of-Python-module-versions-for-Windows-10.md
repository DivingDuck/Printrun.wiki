I try to use in general only the latest actual module versions with Python 3.10.9  
For other operating systems you need to consult requirements.txt and buildinstructions.txt. Check / update to actual module versions (pip list --outdated). Exception are pyglet and CairoSVG where actual versions are not compatible with prior versions. pyglet needs to be a version below 2.0 as the actual version >=2.0 will break code. Same for CairoSVG, need to be below 2.6 as this version is as well not compatible with prior version 2.5.2.

Package                  |Version
-------------------------|--------
altgraph                 |0.17.3
appdirs                  |1.4.4
attrs                    |22.2.0
cairocffi                |1.4.0
CairoSVG                 |2.5.2
cffi                     |1.15.1
colorama                 |0.4.6
cssselect2               |0.7.0
Cython                   |0.29.33
defusedxml               |0.7.1
distlib                  |0.3.6
exceptiongroup           |1.1.0
filelock                 |3.9.0
future                   |0.18.3
iniconfig                |2.0.0
install                  |1.3.5
lxml                     |4.9.2
numpy                    |1.24.2
packaging                |23.0
pefile                   |2023.2.7
Pillow                   |9.4.0
pip                      |23.0
platformdirs             |3.0.0
pluggy                   |1.0.0
Polygon3                 |3.0.9.1
psutil                   |5.9.4
pycparser                |2.21
pyglet                   |1.5.27
pyinstaller              |5.7.0
pyinstaller-hooks-contrib|2022.15
pypiwin32                |223
pyreadline               |2.1
pyserial                 |3.5
pytest                   |7.2.1
python-gettext           |4.1
pywin32                  |305
pywin32-ctypes           |0.2.0
setuptools               |67.2.0
simplejson               |3.18.3
six                      |1.16.0
tinycss2                 |1.2.1
tomli                    |2.0.1
virtualenv               |20.19.0
webencodings             |0.5.1
wheel                    |0.38.4
wxPython                 |4.2.0

(Works as well for latest source code from Kliment). 
Date: 2023-02-12, with Python 3.10, branch master