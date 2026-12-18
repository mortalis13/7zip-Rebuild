# 7zip Re-Build
Based on **7zip build 1900**: https://www.7-zip.org/a/7z1900-src.7z

## Changes
- added numbers for some context menu commands (**0-Add to ZIP, 1-Extract Here, 2-Extract to**) for faster navigation
- added new context menu **3-Extract to Folder or Plain** - extracts an archive contents to a folder if it has more than 1 element in the root or extracts the contents directly into the current folder
- added new context menu **Compress to \*** - creates separate archives for each selected file (currently it opens multiple compress dialogs, though it should be done using some sort of operations queue)
- updated **FileManager** context menu options to be able to enable/disable the added/modified menu items

## Build
- install **Visual Studio 2017** with **C++** support
- initialize VS dev console (1 of 2 options)
  - `Start -> Visual Studio 2017 -> Visual Studio Tools -> VC -> x64 Native Tools Command Prompt for VS 2017`
  - from Windows Command Prompt execute `%comspec% /k "%ProgramFiles%\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvars64.bat"`
- execute from the initialized command prompt
  ```
  cd CPP\7zip\UI\Explorer
  nmake PLATFORM=x64
  cd CPP\7zip\UI\FileManager
  nmake PLATFORM=x64
  ```

The scripts `CPP\build-explorer.bat` and `CPP\build-fm.bat` are also available for convenience (to be run from initialized VS context too).

## Installation
- install the original program version
- download a [release](https://github.com/mortalis13/7zip-User-Build-CPP/releases) and replace **7-zip.dll** and **7zFM.exe**
  - if the original files are locked for replacement, a restart of **explorer.exe** process could be needed (or Windows session restart)
    - kill the process **explorer.exe** from the **Task Manager**
    - start **explorer.exe** again with **File -> Run new task**
    - retry the 7-zip built binaries replacement
- check that **7zFM.exe** lists the changes in context menus in **Tools -> Options -> 7-Zip**
