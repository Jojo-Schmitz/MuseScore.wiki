### Contents

1. [Optional settings and components](#1-optional-settings-and-components)
2. [Links to learning materials](#2-links-to-learning-materials)
3. [Tips & Tricks](#3-tips--tricks)

---
  
## 1. Optional Settings and Components

### 1.1 Using Qt Designer to Edit .ui Items

  * Qt Designer can be used in standalone mode or via Qt Creator to edit **.ui** items seen in the solution.
  * To use standalone, simply open Qt Designer from the Windows start menu or via right-click on a **.ui** file and select "Open with".
  * To integrate Qt Creator into Visual Studio
    * Right-click a **.ui** item in Visual Studio and select **Open With...**
    * Select **Add** then enter the path of your Qt Designer **bin** folder
    * Select **Set as Default** then press **OK**
    * **.ui** items will now open in Qt Designer from within Visual Studio

    ![qt03](https://github.com/user-attachments/assets/1a30f5bc-aa82-4733-9314-d10208b15f34)

---

## 2. Links to Learning Materials

### 2.1 GitHub

  * [GitHub Docs](https://docs.github.com) Official documentation
  * [Git in Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/version-control/git-with-visual-studio?view=vs-2022) from Microsoft Learn
  * [Git and Github Tutorial for Beginners](https://youtu.be/3RjQznt-8kE) A 12-part series of short YouTube videos.

### 2.2 CMake

  * [CMake Official Homepage](https://cmake.org/)
  * [A CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)  
  * [CMake in Visual Studio 2022](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170)  

### 2.3 MuseScore 3.x

  * [MuseScore Developers' Handbook: Git Workflow](https://musescore.org/handbook/developers-handbook/finding-your-way-around/git-workflow)
  * [MuseScore Developers' Handbook: Exploring Code and Data Structures](https://musescore.org/en/handbook/developers-handbook/finding-your-way-around/exploring-code-and-data-structures)
  * [MuseScore Developers' Handbook: Coding Rules](https://musescore.org/en/handbook/developers-handbook/finding-your-way-around/musescore-coding-rules)
  * [MuseScore Plugins API](https://musescore.github.io/MuseScore_PluginAPI_Docs/plugins/html/class_ms_1_1_plugin_a_p_i_1_1_plugin_a_p_i.html)

### 2.4 Microsoft Visual Studio

  * [Microsoft Visual Studio 2022 with C++](https://learn.microsoft.com/cpp/?view=msvc-170)  

### 2.5 Qt

  * [Qt Tutorial for Beginners](https://wiki.qt.io/Qt_for_Beginners) - worth reading all of this short document
  * [Qt Documentaton](https://doc.qt.io/)

---

## 3. Tips & Tricks

### 3.1 Changing options in CMakeList.txt  

Changing options in CMakeList.txt requires a re-build of the CMake cache.

  * In Microsoft Visual Studio 2022, from the **Project** menu select **Delete Cache and Reconfigure**.
   
    ![DeleteCache](https://github.com/user-attachments/assets/7e417b0e-4600-45d9-bec5-fa174ddc1d9b)

  * See StackOverflow discussion: [Disabling CMake option has no effect](https://stackoverflow.com/questions/35744647/disabling-cmake-option-has-no-effect) for more details.

### 3.2 Output debug messages to a file

In Win 11, Qt QDebug sends debug messages of [the debug build](https://musescore.org/en/developers-handbook/how-use-debug-version-musescore) to Terminal/conhost by default, which [does not have "disable word wrap" option](https://github.com/microsoft/terminal/issues/1860#issuecomment-2625554083) unlike previous cmd.

To write to a log file instead, edit [
mscoreMessageHandler in mscore\musescore.cpp](https://github.com/Jojo-Schmitz/MuseScore/blob/3d008bc248fa2da1c895ef99cdbd21f4f83b25fd/mscore/musescore.cpp#L3969) as suggested on https://stackoverflow.com/questions/4954140/how-to-redirect-qdebug-qwarning-qcritical-etc-output/11202102#11202102. Find it under `out\install\x64-debug\bin` or `msvc.install_x64\bin`.