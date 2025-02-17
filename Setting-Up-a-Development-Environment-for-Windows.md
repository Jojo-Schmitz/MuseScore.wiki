## Windows 10/11 with Visual Studio 2022 and Qt 5.15.2

### Overview

1. Download and Install Software Components

   * Microsoft Visual Studio
   * Qt
   * JACK  
   * 7-Zip  
   * MuseScore 3 Dependencies  

2.  Download MuseScore 3.7 Source Code

3.  Build MuseScore 3.7

4.  Helpers

---

### 1. Software Components

You can skip download and installation of components that you already have installed on your computer.  

---

###  1.1 Download Software Components

* Create a local folder on your computer that is not sync'd to a cloud service. (Example: **C:\MS3\Downloads**)  
* Download **Microsoft Visual Studio Community 2022**  
  This version is free for contribution to open source projects: [Microsoft Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/community/)  

* Download the **Qt Online installer** for your OS  
  This version is free for open source use: [Qt Online Installer](https://www.qt.io/download-qt-installer-oss)  

* Download the latest 64-bit release of **JACK**  
  JACK is free to include in your projects: [GitHub JACK Releases](https://github.com/jackaudio/jackaudio.github.com/releases)  

* Download the **7-Zip** installer for your OS.  
  This free software handles .7z compressed archives: [7-Zip](https://www.7-zip.org/) 

* Download the **MuseScore 3 Dependencies** archive, (7-zip file).  
  The archive file contains the following individual components:

  * LAME
  * libogg
  * libsndfile
  * libvorbis
  * libvorbisfile
  * Portaudio
  * WinSparkle
  * zlib

  Download directly from this link: [MuseScore 3 Dependencies](https://s3.amazonaws.com/utils.musescore.org/dependencies.7z)

You now have all the required software in your downloads folder:  

![dev01](https://github.com/user-attachments/assets/c3141b0d-c803-4ffc-9abc-322a1ca39f84)

---

###  1.2 Install Software Components

Install the software components to non cloud sync'd locations on your computer.

---

#### 1.2.1 Install Microsoft Visual Studio 2022

  * Run the installer from the downloads folder.
  * On the **Workloads** tab select Desktop Development with C++
  
![vs01](https://github.com/user-attachments/assets/4dd789dd-0684-42aa-b918-15421c45b106)

  * Click on **Install** to complete the installation.

#### Add the Qt VS Tools Extension

  * Open Visual Studio
  * On the Extension menu select **Manage Extensions**
  * In the search box enter **Qt**
  * Install the Qt Visual Studio Tools from Qt Group

![vs03](https://github.com/user-attachments/assets/3255148f-bfb3-495b-92f1-d3d0d03e566a)

  * Close Visual Studio when requested to trigger the installation of this extension.

---

#### 1.2.2 Install Qt 5.15.2

  * Run the online installer from the download folder.
  * A Qt account is required to install the software.
  * Use your existing Qt account details or create a new (free) account from the installer by using the **Sign up** option.
  * At the **Installation Folder** step make sure to choose **Custom Installation** then click **Next**  

![qt01](https://github.com/user-attachments/assets/2d3b362f-7e94-4b0b-8ba4-cf2139b8199c)

  * At **Select Components** tick **Archive**, then press **Filter** to show older versions of Qt.  
  * Select **Qt 5.15.2** and other components as shown.

    Notes:
    - Qt Design **Studio** is not needed, Qt Designer is, but comes as part of Qt Creator.
    - From Qt 5.12.2 you only need MSVC 2019 64-bit (if you want to build for 64-bit Windows) and/or MSVC 2019 32-bit (if you want to build for 32-bit Windows) and Qt WebEngine, Qt Network Authorization and Qt Debug Informations Files, none of the other parts are needed.
    - From the Build Tools You may want to include the OpenSSL Toolkit, the binaries only, source code is not needed.

![qt02](https://github.com/user-attachments/assets/6b32002f-9163-416c-933d-87c934b6f9f3)


Click **Next** then follow the installation through to the end. (This install can take a little while.)

#### Add Qt to the Windows System Path

  * Open Windows Settings and search for **env**
  * Select **Edit the system environment variables**

![sys01](https://github.com/user-attachments/assets/a6dc3945-e81e-4c94-8d43-84305c675557)

  * Click the **Environment Variables** button
  * In **System Variables**, select **Path** then **Edit**
  * Add the path of your Qt bin folder on the first blank line
  * You can type it in manually or browse for it
  * Example:

![sys02](https://github.com/user-attachments/assets/65b97e6e-df50-4536-b8fc-35769a338f35)

  * Click **OK** then **OK** to confirm the change

---

#### 1.2.3 Install JACK

  * Run the installer. Follow the prompts.

![jack](https://github.com/user-attachments/assets/1e744f00-26af-4cec-9ce8-1e45a5c5111e)

---

#### 1.2.4 Install 7-Zip

  * Run the installer. Follow the prompts.

![7zip](https://github.com/user-attachments/assets/966f535c-25fc-4735-b2fc-697399f1b695)

---

#### 1.2.5 Extract the Dependencies

  * Open the downloaded **dependencies.7z** file and select **Extract** to extract the contents.
  * This create a **dependencies** folder with these contents:  

![depd01](https://github.com/user-attachments/assets/10e3f4a9-f39f-4d21-9f61-d3286f373956)

  * The **libx86** folder can get deleted, if you don't intend to build for 32-bit Windows. Likewise for the libx64 folder and 64-bit Windows.

---

This completes the software installation.  
The next step is to download the MuseScore 3.7.0 source code and to configure Visual Studio to build the MuseScore executable.

---

### 2. Download MuseScore 3.7 Evolution Source Code

  * The source code is hosted on **GitHub** in a repository owned by **Joachim 'Jojo' Schmitz**.
  * You first need to make your own GitHub copy of this repository. This is called a **fork**.
  * Then you need to clone your copy to your local computer.

### 2.1 Forking the MuseScore 3.x Repository

  * Sign in to [GitHub](https://github.com/)
  * If you don't already have an account then [sign up for a free account](https://github.com/)
  * Navigate to the main MuseScore 3.x repository [Jojo-Schmitz/MuseScore](https://github.com/Jojo-Schmitz/MuseScore)

The page should look like this:  
  
![GitHub01](https://github.com/user-attachments/assets/4c554ba0-d9dc-458e-98b9-37e689c9ab49)

  * Click on the **Fork** button near the top-right of the page
  * Choose a name for your copy of the repository

![fork02](https://github.com/user-attachments/assets/428ae1e3-b2c1-4d3c-a0b4-b5836b6d5ab9)

  * Click the **Create Fork** button at the bottom-right.
  * It only takes seconds to create the fork.  
  * This is your own personal copy of the MuseScore 3.x repository and it is ready to be cloned to your local computer.

![fork03](https://github.com/user-attachments/assets/d5bc5959-a525-4801-aaba-deb9122d06cc)

---

### 2.2 Cloning Your Personal Repository to Your Local Computer

  * Open Visual Studio 2022
  * Choose **Continue without code**
  * On the main menu select **Git** then **Clone Repository**
  * Copy and paste the URL of your personal MuseScore 3.x repository into the **Repository location** field.
  * Select a path for your local copy in the **Path** field  

    * Note: The details shown below are only my examples
    * Make sure to use the values for your personal repository and preferred path

![Repo01](https://github.com/user-attachments/assets/b504b4f0-2f2a-4d95-a14b-01847875ba0b)

  * Click the **Clone** button
  * Wait while your repository is cloned from GitHub to your local computer

![Repo02](https://github.com/user-attachments/assets/7b6da9ab-f5bc-4377-8133-698ec3076e53)

  * Close Visual Studio

---

### 2.3 Add the MuseScore 3 Dependencies to Your Local Repo

  * Move the **dependencies** folder created in step 1.2.5 into your cloned repo.

![Repo03](https://github.com/user-attachments/assets/8b9f5b30-84ac-4eca-843c-a4d45ba7acab)

---

### 2.4 Configure Qt in Visual Studio

  * Open Visual Studio
  * From the **Extensions** menu select **Qt VS Tools** and then **Qt Versions**
  * Click on **Autodetect** to finish the setup

![vs02](https://github.com/user-attachments/assets/1285c1f8-13ac-4cb7-aa13-9e6d937e2cf7)

---

The MuseScore source code and all dependencies are now ready for a build.

---

### 3. Build MuseScore 3.7

### 3.1 Run CMake

  * In Visual Studio click on **File** then **Open** then **Folder**
  * Select your MuseScore 3.7 Repo folder
  * This will start **CMake** which should complete with the message **CMake generation finished**

![CMake01](https://github.com/user-attachments/assets/48efd342-c5d3-461b-80e4-4a95138026cf)

  * Set the **Target System** to **Local Machine** and **Configuration** to **x64 Release**

![CMake02](https://github.com/user-attachments/assets/65331bd4-4dd2-476d-ab02-6aa9859c5899)

  * This will re-run **CMake** which should again finish with **CMake generation finished**
  * From the **Build** menu select **Build All**
  * This will process the local repo and should complete with the message **Build All succeeded.**
  * From the **Build** menu select **Install mscore** which should finish with **Install succeeded.**

![Build01](https://github.com/user-attachments/assets/a3a910ce-0216-451a-bafc-55965393b754)

  * This creates MuseScore3.exe in the folder indicated before the **Install succeeded** message.
  * Your personal version of **MuseScore 3.7 Evolution** is ready to run!

    Note: only ever run MuseScore from the Install location, never from the Build location

---

### 4. Helpers

This is a list of optional settings, components etc. and links to learning material

#### 4.1 Using Qt Designer to Edit .ui Items

  * Qt Designer can be used in standalone mode, directly or via Qt Creator (which it is a part of), to edit .ui items seen in the solution, or it can be integrated into Visual Studio.
  * To use standalone, simply open Qt Designer from the Windows start menu or via right-click on a .ui file and "Open with".
  * To integrate Qt Creator with Visual Studio
    * Right-click a **.ui** item in Visual Studio and select **Open With...**
    * Select **Add** then enter the path of your Qt Designer **bin** folder
    * Select **Set as Default** then press **OK**
    * **.ui** items will now open in Qt Designer from within Visual Studio

![qt03](https://github.com/user-attachments/assets/1a30f5bc-aa82-4733-9314-d10208b15f34)

#### 4.2 Learning Material

  * [GitHub Docs](https://docs.github.com)  

  * [Microsoft Visual Studio 2022 with C++](https://learn.microsoft.com/cpp/?view=msvc-170)  

  * [MuseScore Developers' Handbook: Git Workflow](https://musescore.org/handbook/developers-handbook/finding-your-way-around/git-workflow)  

  *  [Git in Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/version-control/git-with-visual-studio?view=vs-2022)  

  * [CMake in Visual Studio 2022](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170)  

  * [A CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
