This is remarkup from Phabricator.  As long as it sticks around a formatted version is available at https://canopyner.exana.io/w/pyqt_build_setup/.

= 5.7 =

This setup will allow for building of both the PyQt5-tools wheel (for the Designer plugin) and the EPyQ service tool installer.

* Required
 * [[https://git-scm.com/download/win | Git]] (Some recent version)
  * I like it for the Git Bash prompt
  * I "Use Git from the Windows Command Prompt"
   * Adds it to the path which is needed.
  * I "Checkout as-is, commit as-is"
 * [[https://www.mercurial-scm.org/downloads | Mercurial (Hg)]] (Some recent version)
  * Others will likely work but I have used `Mercurial 4.0 Inno Setup installer - x64 Windows - does not require admin rights`
 * [[https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe | `python-3.5.2.exe`]] (Use latest 3.5)
  * Check "Add Python 3.5 to PATH"
  * "Customize installation"
  * Select "Next" on the "Optional Features" page
  * Check "Install for all users"
  * Continue with defaults
 * [[http://download.qt.io/official_releases/qt/5.7/5.7.0/qt-opensource-windows-x86-msvc2015-5.7.0.exe | `qt-opensource-windows-x86-msvc2015-5.7.0.exe`]]
  * Must be copied to the virtual or it will complain about running from a network drive
  * Skip the Qt Account page
  * It's not a problem, but there is no need to "Launch Qt Creator"
 * [[http://download.microsoft.com/download/5/f/7/5f7acaeb-8363-451f-9425-68a90f98b238/visualcppbuildtools_full.exe?fixForIE=.exe&__hstc=268264337.2569c641c773caddb87fb586278e57cf.1469796003870.1469796003870.1469796003870.1&__hssc=268264337.1.1469796003870&__hsfp=2564565161 | `visualcppbuildtools_full.exe`]]
 * [[http://www.peak-system.com/produktcd/Drivers/PeakOemDrv.exe | `PeakOemDrv.exe`]]
  * Select at least "PCAN-Basic"
 * pyqtdeploy
  * Open a command shell
  * Run `pip3 install --user pyqtdeploy`
 * ~~PyQt5~~
  * Open a command shell
  * Run `pip3 install --user pyqt5`
  * This ought to be installed as a dependency of `pyqtdeploy`, but it is not so we install it manually.
 * ~~SIP~~
  * Open a command shell
  * Run `pip3 install --user sip`
 * Setup `sysroot`
  * Create a directory named `sysroot` next to where you will checkout the project to be deployed
  * Open a command prompt in the `sysroot` directory
   * Run `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --sysroot . --package python --system-python 3.5 install`
    * ~~Requires that `pyqtdeploycli` be patched per [[https://www.riverbankcomputing.com/pipermail/pyqt/2016-July/037823.html | this email]] until the patch is accepted and an update is released~~
  * Open an administrative command prompt in the `sysroot` directory
   * Run `mklink /d qt-5.7.0 C:\Qt\Qt5.7.0\5.7\msvc2015`
    * DIFF-64: Run `mklink /d qt-5.7.0 C:\Qt\Qt5.7.0\5.7\msvc2015_64`
 * Setup `src`
  * Create a directory named `src` next to where you will checkout the project to be deployed
  * [[http://downloads.sourceforge.net/project/pyqt/sip/sip-4.18.1/sip-4.18.1.zip | `sip-4.18.1.zip`]]
   * Extract directly to the `src` directory, a subdirectory will be created
   * Rename the subdirectory with a `-native` suffix and extract another copy
   * Open a command window in the `sip-4.18.1-native` directory
   * Run
    * `set SYSROOT=%cd%\..\..\sysroot`
     * Do not quote the path even with spaces, causes issues down in `pyqtdeploycli` because `QFileInfo::isRelative()` ends up considering the path relative seemingly because of the `"`s which is a problem in `Project._fileinfo_from_user()`
    * `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"`
     * DIFF-64: `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x64`

    * `mkdir "%SYSROOT%\native"`
    * `python configure.py --static --sysroot="%SYSROOT%\native"`
    * `set CL=/I"%SYSROOT%/include/python3.5"`
    * `nmake`
    * `nmake install`
    * `cd ..\sip-4.18.1`

    * `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package sip --target win-32 configure`
     * DIFF-64: `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package sip --target win-64 configure`
    * `python configure.py --static --sysroot="%SYSROOT%" --no-tools --use-qmake --configuration=sip-win.cfg`
    * `"%SYSROOT%\qt-5.7.0\bin\qmake.exe"`
    * `nmake`
    * `nmake install`


  * [[http://downloads.sourceforge.net/project/pyqt/PyQt5/PyQt-5.7/PyQt5_gpl-5.7.zip | `PyQt5_gpl-5.7.zip`]]
   * Extract directly to the `src` directory, a subdirectory will be created
   * Rename the subdirectory with a `-designer` suffix and extract another copy
   * Open a command window in the `PyQt5_gpl-5.7-designer` directory and run
    * `set SYSROOT=%cd%\..\..\sysroot`
     * Do not quote the path even with spaces, causes issues down in `pyqtdeploycli` because `QFileInfo::isRelative()` ends up considering the path relative seemingly because of the `"`s which is a problem in `Project._fileinfo_from_user()`
    * `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqt5 --target win-32 configure`
     * DIFF-64: `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqt5 --target win-64 configure`
    * Edit `pyqt5-win.cfg`
     * Add `py_pyshlib = python35.dll`
      * Added because without I get `The Qt Designer plugin was disabled because a dynamic Python library couldn't be found.`
      * `\\\` also works instead of `/`
      * It would be really nice to find this at runtime somehow instead of hardcoding at build time
     * Replace `py_pylib_lib` with `py_pylib_lib = python%(py_major)%(py_minor)`
      * Shouldn't need to do this but it won't build otherwise.  Have not tried to fix otherwise.
      * `LINK: fatal error LNK1181: cannot open input file 'python3.5m.lib'`
    * Edit `designer\designer.pro-in`
     * `DEFINES     += PYTHON_LIB='"\\\"@PYSHLIB@\\\""'`
      * Without this the spaces in the path get messed up
      * Quoting per http://stackoverflow.com/a/24010395
    * `python configure.py --static --sysroot="%SYSROOT%" --no-tools --no-qsci-api --no-qml-plugin --configuration=pyqt5-win.cfg --qmake="%SYSROOT%\qt-5.7.0\bin\qmake.exe" --confirm-license --sip="%SYSROOT%\native\sip.exe" --bindir="%SYSROOT%\pyqt5-install\bin" --destdir="%SYSROOT%\pyqt5-install\dest" --designer-plugindir="%SYSROOT%\pyqt5-install\designer" --enable=QtDesigner"`
     * Removed `--no-designer-plugin` since there is no existing distribution of this file and it is needed for us to use Qt Designer
      * Seems we'll need to do two builds.  One with the Designer plugin and one without, I think.
    * `"%SYSROOT%\qt-5.7.0\bin\qmake.exe"`
    * `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"`
     * DIFF-64: `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x64`
    * `nmake`
    * `nmake install`
   * Open a command window in the `PyQt5_gpl-5.7` directory and run
    * `set SYSROOT=%cd%\..\..\sysroot`
     * Do not quote the path even with spaces, causes issues down in `pyqtdeploycli` because `QFileInfo::isRelative()` ends up considering the path relative seemingly because of the `"`s which is a problem in `Project._fileinfo_from_user()`
    * `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqt5 --target win-32 configure`
     * DIFF-64: `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqt5 --target win-64 configure`
    * Edit `pyqt5-win.cfg`
     * Remove `_QOpenGLFunctions_ES2` from the `Qt 5.6` section
     * Add `py_pyshlib = python35.dll`
      * Added because without I get `The Qt Designer plugin was disabled because a dynamic Python library couldn't be found.`
      * So maybe this is only needed in the other section for building Designer?
     * Replace `py_pylib_lib` with `py_pylib_lib = python%(py_major)%(py_minor)`
      * Shouldn't need to do this but it won't build otherwise.  Have not tried to fix otherwise.
      * `LINK: fatal error LNK1181: cannot open input file 'python3.5m.lib'`
    * `python configure.py --static --sysroot="%SYSROOT%" --no-tools --no-qsci-api --no-qml-plugin --configuration=pyqt5-win.cfg --qmake="%SYSROOT%\qt-5.7.0\bin\qmake.exe" --confirm-license --sip="%SYSROOT%\native\sip.exe" --no-designer-plugin"`
    * `"%SYSROOT%\qt-5.7.0\bin\qmake.exe"`
    * `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"`
     * DIFF-64: `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x64`
    * Edit `QtGui\sipQtGuiQPicture.cpp`
     * Line 681 runs into an internal compiler bug, see [[https://www.riverbankcomputing.com/pipermail/pyqt/2016-July/037824.html | the maillist thread]]
     * {P6}
    * `nmake`
    * `nmake install`

  * [[https://github.com/altendky/pyqt5-tools | PyQt5-tools]]
   * Checkout the repo or download a ZIP and locate it in the `src` directry
   * Open a command window in the `pyqt5-tools` directory and run
    * `set SYSROOT=%cd%\..\..\sysroot`
    * `python venv.py --rebuild`
    * `activate`
    * `python setup.py bdist_wheel`
   * To upload to PyPi, run `twine upload <file>`.

  * [[https://download.qt.io/archive/qt/5.7/5.7.0/submodules/qtcharts-opensource-src-5.7.0.zip | qtcharts-opensource-src-5.7.0.zip]]
   * `set SYSROOT=%cd%\..\..\sysroot`
   * `"%SYSROOT%\qt-5.7.0\bin\qmake.exe" CONFIG+=static`
   * `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"`
   * `nmake`
   * `nmake install`

  * [[https://sourceforge.net/projects/pyqt/files/PyQtChart/PyQtChart-5.7/PyQtChart_gpl-5.7.zip | PyQtChart_gpl-5.7.zip]]
   * `set SYSROOT=%cd%\..\..\sysroot`
   * `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqtchart --target win-32 configure`
    * DIFF-64: `"%APPDATA%\Python\Python35\Scripts\pyqtdeploycli" --package pyqtchart --target win-64 configure`
   * `python configure.py --static --sysroot="%SYSROOT%" --no-sip-files --no-qsci-api --qmake="%SYSROOT%\qt-5.7.0\bin\qmake.exe" --sip="%SYSROOT%\native\sip.exe" --qtchart-version=2.0.1 --configuration=pyqtchart-win.cfg`
   * `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"`
   * `nmake`
   * `nmake install`
 * [[https://download.qt.io/official_releases/qt-installer-framework/2.0.3/QtInstallerFramework-win-x86.exe | `QtInstallerFramework-win-x86.exe`]] (v2.0.3)
 * EPyQ
  * Clone into the `src` directory from [[https://github.com/altendky/st]]
   * Open a command window in the `ST` directory and run
    * `set SYSROOT=%cd%\..\..\sysroot`
     * Do not quote the path even with spaces, causes issues down in `pyqtdeploycli` because `QFileInfo::isRelative()` ends up considering the path relative seemingly because of the `"`s which is a problem in `Project._fileinfo_from_user()`
    * `python venv.py`
    * `activate`
    * `python deploy_win.py`
    * Binary installer will be available in the `src` directory
* Optional
 * Guest additions
  * From the VirtualBox machine window, `Devices > Insert Guest Additions CD Image...` and follow on.
 * `TortoiseGit-2.2.0.0-64bit.msi`
 * `npp.6.9.2.Installer.exe`
  * `Settings > Preferences... > Tab Settings > Replace by space` (check the box)