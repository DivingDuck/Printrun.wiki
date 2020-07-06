This instruction is for building the Windows version of Printrun.

Please download/update to actual Python release. This is Python 3.7 (64bit) as version 3.8 isn't supported by VS2019 up to now.

This instructions is based on file buildinstructions.txt and differ only on parts that need to be changed for VS2019 (at least for me). Leave me a comment if you have suggestions for better ways doing this.

1. Open a new project in VS2019 and clone the project from [https://github.com/kliment/Printrun](https://github.com/kliment/Printrun.git)

2. Mark pronterface.py as start element for the project and open it once in editor.

Visual Studio 2019 will now recognize the file requirments.txt and ask for creating a virtual environment. Say Yes and follow step 3.

3. Create a new virtual environment with name **v3** for actual Python 3.7 (64bit) as actual environment. This will take some time.

   Please update after installation all modules to its actual versions. There is one module that should not updated to the last version: use pyglet version 1.5.5 instead of latest version 2.0.dev0. Pls. see at the end of this page a listing of module versions that I am using

   **Note:** Please check that you select the new environment (v3) as actual Python environment

4. In addition you need to install simplejson, cython, wheel, pyinstaller +[pypiwin32, polygon3, ] see remark *1
5. Now open VS 2019 Developer command line window:
6. Activate your virtual environment:

      `v3\Scripts\activate`

7. **Note:** pyinstaller version 3.6 will not create a working executable file. You need to change it to actual developer version. This is valid as long as there is no official new release available. Please find a discussion about pyinstaller error for more information here: [https://github.com/pyinstaller/pyinstaller/issues/2137](https://github.com/pyinstaller/pyinstaller/issues/2137)

   **Run in virtual environment (v3):**

       `pip uninstall pyinstaller`

       `pip install https://github.com/pyinstaller/pyinstaller/archive/develop.zip`

8. Building Pronterface.exe

     `python setup.py build_ext --inplace`

     `pyi-makespec -F --add-data images/*;images --add-data *.png;. --add-data *.ico;. -w -i pronterface.ico pronterface.py`

    `pyinstaller --clean pronterface.spec -y`

Once you get the message `INFO: Building EXE from EXE-00.toc completed successfully`you will find two additional directories called _\build_ and _\dist_ in your source directory. The executable Pronterface.exe is located in _\dist_

Remarks
*1 pyinstaller (develop version 4.0.dev0) errors/missing modules
   - ModuleNotFoundError: No module named 'win32com' --> add pypiwin32
   - missing module Polygon3: -->add Polygon3

List of all used Python module versions for Windows version

Package        Version
-------------- ---------
altgraph       0.17
appdirs        1.4.4
cairocffi      1.1.0
CairoSVG       2.4.2
cffi           1.14.0
cssselect2     0.3.0
Cython         0.29.20
defusedxml     0.6.0
future         0.18.2
lxml           4.5.1
numpy          1.19.0
pefile         2019.4.18
Pillow         7.2.0
pip            20.1.1
Polygon3       3.0.8
psutil         5.7.0
pycparser      2.20
pyglet         1.5.7
pyinstaller    4.0.dev0
pypiwin32      223
pyreadline     2.1
pyserial       3.4
pywin32        228
pywin32-ctypes 0.2.0
setuptools     49.1.0
simplejson     3.17.0
six            1.15.0
tinycss2       1.0.2
webencodings   0.5.1
wheel          0.34.2
wxPython       4.1.0