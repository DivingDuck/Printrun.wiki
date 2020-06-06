This instruction is for building the Windows version of Printrun.

Please download/update to actual Python release. This is Python 3.7 (64bit) as version 3.8 isn't supported by VS2019 up to now.

This instructions is based on file buildinstructions.txt and differ only on parts that need to be changed for VS2019 (at least for me). Leave me a comment if you have suggestions for better ways doing this.

1. Open a new project in VS2019 and clone the project from [https://github.com/kliment/Printrun](https://github.com/kliment/Printrun.git)

2. Mark pronterface.py as start element for the project and open it once in editor.

Visual Studio 2019 will now recognize the file requirments.txt and ask for creating a virtual environment. Say yes and follow step 3.

3. Create a new virtual environment with name v3 for actual Python 3.7 (64bit) as actual environment. This will take some time.

   Please update after installation all modules to its actual versions.

   **Attention:** Please check that you select the new environment (v3) as actual Python environment

4. In addition you need to install simplejson, cython, wheel, pyinstaller
5. Now open VS 2019 Developer command line window or developer shell:
6. Activate your virtual environment:

      `v3\Scripts\activate`

7. **Attention:** pyinstaller version 3.6 will not create a working executable file. You need to change it to actual developer version. This is valid as long as there is no official new release available. Please find a discussion about pyinstaller error for more information here: [https://github.com/pyinstaller/pyinstaller/issues/2137](https://github.com/pyinstaller/pyinstaller/issues/2137)

   **Run in virtual environment (v3):**

       `pip uninstall pyinstaller`

       `pip install https://github.com/pyinstaller/pyinstaller/archive/develop.zip`

8. Building Pronterface.exe

     `python setup.py build_ext --inplace`

     `pyi-makespec -F --add-data images/*;images --add-data *.png;. --add-data *.ico;. -w -i pronterface.ico pronterface.py`

    `pyinstaller --clean pronterface.spec -y`

After success you will find two additional directories called _\build_ and _\dist_ in your source directory. The executable Pronterface.exe is located in _\dist_


