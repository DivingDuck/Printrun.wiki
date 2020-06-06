This instruction is for building the Windows version of Printrun.

Before starting download/update to actual Python release. This is Python 3.7 (64bit) as version 3.8 isn't supported by VS2019 up to now.

This instructions is based on file buildinstructions.txt and I differ only on parts that need to be change because of actual 

1. Open a new project in VS2019 and clone the project from [https://github.com/kliment/Printrun](https://github.com/kliment/Printrun.git)
2. Mark pronterface.py as start element for the project and open it once in editor.

Visual Studio 2019 will now recognize the file requirments.txt and ask for creating a virtual environment. Say yes and follow step 3.

3. Create a new virtual environment with name v3 for actual Python 3.7 (64bit) as 
   actual environment. This will take some time.
   After installation update all modules to actual version.
   Attention: please check that you select the new environment (v3)

4. In addition install simplejson, cython, wheel, pyinstaller
5. switch to VS 2019 Developer CMD:
6: Activate virtual environment:
     v3\Scripts\activate

7. **Attention:** Change actual pyinstaller version 3.6 to actual developer version. This is valid as long as there is no official new release available. Please find a discussion about pyinstaller error for more information here: 
   https://github.com/pyinstaller/pyinstaller/issues/2137

   **Run in virtual environment (v3):**
     pip uninstall pyinstaller
     pip install https://github.com/pyinstaller/pyinstaller/archive/develop.zip
8. Building Pronterface.exe:
     python setup.py build_ext --inplace
     pyi-makespec -F --add-data images/*;images --add-data *.png;. --add-data *.ico;. -w -i pronterface.ico pronterface.py
    pyinstaller --clean pronterface.spec -y


