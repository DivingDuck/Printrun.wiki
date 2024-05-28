### Branch Test (is outdated pls. use branch testPython3.10):

<details>
 RC8+latest changes from kliment repository+my changes (see below)

Changes to original Project from Kliment:

Some clean-up's of depreciated workarounds and add library pycairo for running projector from source only.
Add missing library pycairo, simplejson and polygon3 to buildpackage-win.yml and buildpackage-win (2).yml 

Add GTK3(x32 and x64) bundle for windows users as submodule https://github.com/DivingDuck/PrintrunGTK3 to the project (needed for projector).
> `git submodule add https://github.com/DivingDuck/PrintrunGTK3`

> `git submodule update --init --recursive`

Corrections due to incompatibility with Python >3.7 and actual wx in projector.py:
> Replacing time.clock() with time.perf_counter() --> Deprecated since Python 3.3 and deleted in Python 3.8
> Replacing wx.FutureCall with wx.CallLater --> wxPyDeprecationWarning

release_windows.bat: change to latest wxpython developer version, 
> add --use-deprecated=html5lib for wxpython snapshot builds. See: https://github.com/wxWidgets/Phoenix/issues/2102 
> Valid till wxpython change the hmtl page for snapshot builds or pip version 22.x will stop the usage of deprecated html5lib.

Add an additional github windows workflow "buildpackage-win (2).yml" for Test branch

Change requirements.txt from wxPython (== 4.1.0) to wxPython (>= 4.1.1) to prevent a compiler error / crash as wxPython 4.1.1 seems to be the minimum version

Windows workflow now supports all Python versions from 3.6 to 3.9:
wxpython version 4.1.2a1.dev5226+a843ed14 is latest version with support for py3.6 (x86/x64), py3.7(x86), py3.8(x86), py3.9(x86).


**Source code**
https://github.com/DivingDuck/Printrun/tree/test

**Pre-Releases:**

~~https://github.com/DivingDuck/Printrun/actions/runs/1889416830 (23. Feb. 2022)~~

**2022-03-17**
Include updates of latest changes from kliment, remove support for Python 3.6, x86 support only for py3.8, py3.9 available (snapshot build wxPython version 4.1.2a1.dev5226+a843ed14)

~~https://github.com/DivingDuck/Printrun/actions/runs/1999495677 (17. March 2022)~~

**2022-05-18**
Include updates of latest changes from kliment/volconst. In addition a correction for Gcode view, Issue #1252: Don't process slider values till self.model exist. In addition adding logging.info in case a user try to move the slider (https://github.com/kliment/Printrun/commit/4a4f449aaaa24b09c2c854ed740004e253619a6b). Starting with this version I drop x86 support as there are no longer wxPython developer libraries for x86 available. (snapshot build wxPython version 4.1.2a1.dev5355+6a5e93d0)

~~https://github.com/DivingDuck/Printrun/actions/runs/2345584765 (18. May 2022)~~

**2022-06-20**
Deactivate automated x86 builds in Actions. Update for release_windows.bat

~~https://github.com/DivingDuck/Printrun/actions/runs/2525453711 (20. June 2022)~~

**2022-09-11**
Latest update from Kliment [Look in imagefile and pixmap paths as created by pip (#1285) ](https://github.com/kliment/Printrun/commit/e60a93fd6c0216d57f5dc0a78118e89e9fda2d9a)

~~https://github.com/DivingDuck/Printrun/actions/runs/3033345862~~

</details>


### Branch TestPython3.10 (is outdated pls. use branch master):
This branch is based on branch test. Plan is to transfer the changes to the branch test later after some tests and then delete this branch.

<details>

**Source code**
https://github.com/DivingDuck/Printrun/tree/testPython3.10
In addition add sub module PrintrunGTK3 via:

> `git submodule add https://github.com/DivingDuck/PrintrunGTK3`

> `git submodule update --init --recursive`

**Pre-Releases:**

**2022-08-22**

First automated build for Python 3.10. I update the workflow for windows buildpackage-win (2).yml, release_windows.bat and requirements.txt.
In addition there was an compiler error in projectlayer.py where the two functions DrawBitmap and callLater expect integer values instead of an float value for offsets and time.

Supported Python versions are 3.7, 3.8, 3.9 and 3.10. Only 64 bit versions. 32 bit is not longer supported. You can find the actual builds here (they are all based on the same code but build with different Python versions):

~~https://github.com/DivingDuck/Printrun/actions/runs/2905413578~~

**2022-09-11**
Latest update from Kliment [Look in imagefile and pixmap paths as created by pip (#1285) ](https://github.com/kliment/Printrun/commit/e60a93fd6c0216d57f5dc0a78118e89e9fda2d9a)

~~https://github.com/DivingDuck/Printrun/actions/runs/3033384783~~

Scroll to bottom and choose one of the artifacts.

**2022-12-21**

Correction for xwPython. wxPython 4.2 is released for quite some time now. I removed the development version of wxPython in release_windows.bat, requirements.txt and github action workflow for windows ([buildpackage-win (2).yml](https://github.com/DivingDuck/Printrun/blob/testPython3.10/.github/workflows/buildpackage-win%20(2).yml)) and add Python 3.10 which work fine for Windows 10. 

There seems to be a problem for the mac version that is not fixed for now.

Correction for pyglet. The new version 2.0 is not compatible with version 1.x. See issue [1291](https://github.com/kliment/Printrun/issues/1291).
Modification for requirements.txt and release_windows.bat

~~https://github.com/DivingDuck/Printrun/actions/runs/3748727767~~

**2023-01-30**

Add latest updates from Kliment. In addition I need to downgrade the latest cairosvg version to < 2.6.0 because of a locale error when running the projector feature. wxPython 4.2.0 will be the minimum version from now on. Change in requirements.txt:
wxPython >= 4.2.0, 
cairosvg >= 1.0.9, < 2.6.0

Change in workflow buildpackage-mac: 
change Python version from 3.8. to 3.10

Updated release_windows.bat for cairosvg workaround.

~~https://github.com/DivingDuck/Printrun/actions/runs/4048241686~~

Scroll to bottom and choose one of the artifacts.

</details>

### Branch master

**2023-02-03**

Branch master is now updated with all changes from branch Test and testPython3.10. In addition all updates from here are now integrated in the [original repository from Kliment](https://github.com/kliment/Printrun) and updated with the latest additional changes from there.

**Source code**
https://github.com/DivingDuck/Printrun/tree/master

In addition update submodule PrintrunGTK3 via:

> `git submodule update --init --recursive`

(See updated [Windows install instructions](https://github.com/DivingDuck/Printrun/tree/master#windows-1))

**Pre-Releases:**

https://github.com/DivingDuck/Printrun/actions/runs/4082620553

**2023-02-12**

Updated translation templates, German translation and solve issue #1295 and #1300 (Logging error):

<details>
In case you get the error `--- Logging error ---`: The workaround is to set the logging path manually to an exiting location. See issue: https://github.com/kliment/Printrun/issues/1295

![LogPath](https://user-images.githubusercontent.com/8143022/214117942-aaf9c994-f3e9-4a3f-b8a5-34b8ea6b692b.PNG)
</details>

Changes are merged into original repository from Kliment.

https://github.com/DivingDuck/Printrun/actions/runs/4157051559

**2023-03-29**

Based on the official release version 2.0.0.

In addition includes latest updates from the original repository and exchange of module pyreadline to pyreadline3. See issue https://github.com/kliment/Printrun/issues/1332

**https://github.com/DivingDuck/Printrun/actions/runs/4558644633**

**2024-05-27**

Based on latest build before releasing 2.1.0

Windows: https://github.com/DivingDuck/Printrun/actions/runs/9251508546

MacOS12: https://github.com/DivingDuck/Printrun/actions/runs/9251508548




### Branch [rm_cairosvg](https://github.com/DivingDuck/Printrun/tree/rm_cairosvg) (is outdated pls. use branch upd_translation)

<details>

**2023-11-21**

Based on the official release version 2.0.1.

In addition includes latest updates from the original repository (especially the latest changes from neofelis2X regarding projectlayer).
+Remove cairosvg from windows build. Since merge of [#1387](https://github.com/kliment/Printrun/pull/1387) we use wxPython.svg instead. 
Packages cairosvg, cffi, cairocffi and submodule PrintrunGTK3 are not longer needed for projectlayer.py and became obsolete.
I add support for x86 (32-bit windows version) and Python version 3.11. Pronsole.exe is now part of the windows executable file set.

**Pre-Releases:**

~~https://github.com/DivingDuck/Printrun/actions/runs/6949387971~~

**2024-01-10**

In addition  remove support for Python 3.7. Please find a list of all changes here: https://github.com/kliment/Printrun/pull/1400

**https://github.com/DivingDuck/Printrun/actions/runs/7465958653**

Changes are merged into original master repository from Kliment and back into my master branch.

</details>

### Branch [upd_translation](https://github.com/DivingDuck/Printrun/tree/upd_translation)
Based on the official release version 2.0.1, Branch rm_cairosvg and all additional updates from Branch master

Update for all translation files as preparation for a new release.

**2024-01-20**

pronterface.py:
- Add more translation strings
- Fix wrong translation string that cause pygettext.py an extraction error (Line 1748).

projectlayer.py:
- Minor update for a tool tip string

pronsole.py:
- Most of strings are translatable now.
- Line 851, add baud rate 250000 for complete_connect

Translation files:
- Removed plater localization files for all languages
- Updated general translation template
- Updated translation files and deleted unused translation strings for all existing localization's.
- German translation is 100% complete. Review is welcome.  
- All other language translations need an update from translators.

.gitignore:
- Slightly updated.

**2024-01-30**

readme.md:

- Slightly modified note for osx users: "right click" to "right- or ctrl click". See https://github.com/kliment/Printrun/issues/1405

viz.py:

- Add more translations strings

gcodeplater.py:

- Missing translation for line 97: Window title "G-Code Plate Builder"

gcview.py:

- correct string from "Fit to plate" to "Fit to view" and add long help
- add missing Reset view [R]
- made windows title translatable 'G-Code Viewer' line 527
- shortcut [+] works for numeric keypad, but not for keyboard
- Line 73: ZOOM_IN_KEYS = wx.WXK_PAGEDOWN, 388, wx.WXK_RIGHT, ord('=')
    Guess, this was a mistaken input, so I changed ord('=') to ord('+')
    This will take care that users w/o numeric key pad can use zoom with [+]

stltool.py

- add translation

stlplatter.py

- add some translation strings

Over all the translations strings increased from 603 to 792 up to now. I must say I'm surprised about the amount we already have (and it is still not complete (eg. gcoder.py what I will left open for now)

**2024-02-10**

pronterface.py:

- During my tests I found an additional problem with keyboard short cuts that prevent inputs of some characters in the in the console window, is fixed now

buildpackage-win.yml and release_windows.bat:

- In addition I also fixed the low case for program names to capital case as @neofelis2X mentioned for your update in https://github.com/kliment/Printrun/pull/1407 in the windows build action

release_windows.bat:

- add locale to distribution folder so that it is part of the file set for distribution

gcview.py:

- Delete spurious spaces as mentioned from you

log.py:

- more translation

buildpackage-win.yml:

- The windows build include the translation files to the distribution package

**2024-04-14**

- Move user inquiry on first place before initializing the exit procedure, make the consequences of exit a print more transparent https://github.com/kliment/Printrun/issues/1415

- When hit temp button Off for heater or bed a conversion error occurs and heaters won't go off:
Error message: "You must enter a temperature. (ValueError("could not convert string to float: 'off'"))"

- Update translation master and language files.

**2024-04-17**

- pronsole.py, set_temp_preset, self.temps, and self.bedtemps:
Different notation in upper and lower case for filament types causes Pronterface to list double filament preset entries. Changed filament names to upper case.

- Update translation master and language files.

**2024-05-25**

printrun/pronsole.py and printrun/gcview.py
- Typo correction and update of translation files

**2024-05-26**

printrun/pronterface.py
- Fix problem with SD-Printing that cause a none type error

printrun/pronsole.py and requirements.txt
- fix issue https://github.com/kliment/Printrun/issues/1420 (replacement for appdirs)

printrun/pronsole.py
- and polish % progress for sd print in pronsole window

printrun/pronterface.py
- Update copyright information from 2020 to 2024

Includes also all actual updates from Branch master

Pull requests: 
-https://github.com/kliment/Printrun/pull/1406
-https://github.com/kliment/Printrun/pull/1426

Changes are merged into original master repository from Kliment and back into my master branch.

**Pre-Releases:**

~https://github.com/DivingDuck/Printrun/actions/runs/7596199423~

https://github.com/DivingDuck/Printrun/actions/runs/9251122277

Scroll to bottom and choose one of the artifacts.