# How to get and install MuseScore 3.7 Evolution<a href="#note1" id="note1ref"><sup>*)</sup></a>

## Pre-requisites for Installation

* A computer meeting the specification for running 3.6.2. (See also [Musescore 3 Installation Guide](https://handbook.musescore.org/3/getting-started/download-and-installation))<br>
   Note: Actually for Mac it needs to be macOS 10.13 (for Intel) resp. macOS 11.0 (for Apple silicone) at least rather than macOS 10.10.

* An OS which can extract .zip archives **and** .7z archives (like the latest Windows 11)<br>
 -- or --<br>
 The 7-Zip File Manager (free and open-source software, available from [7-Zip](https://www.7-zip.org/)).<br>
 If you're fine with using a (Windows) PortableApp: 7-Zip is not needed, it comes as a self-extracting archive inside a .zip archive (which Windows can handle since long).

* A GitHub account for downloading Musescore 3.7 Evolution artifacts (a free account is sufficient).
   Note: no longer needed if you just want the latest version!

* Up to date antivirus, since this is always a sensible precaution when installing software.

## Installing Musescore 3.7 Evolution

* The procedure is shown for Windows 10 and later and takes only a few minutes. Other O/S installations are similar, although for macOS there have been reported some mixed results, esp. for Macs using Apple silicone AKA M1/M2, so for that please check [this forum post](https://musescore.org/en/node/347226#comment-1244134). Seems the (no) sound issue has been resolved now, the lack of notarization too has been resolved now (for all builds except those for PRs)!<br>

To obtaín the latest version, go to https://github.com/Jojo-Schmitz/MuseScore/releases/tag/continuous and download the file that matches your Operating System and architecture.

<!--<img width="1200" height="512" alt="Screenshot 2026-11-04 131019" src="https://github.com/user-attachments/assets/57170554-e6ac-4980-897a-ac949d8650fc" />-->
<img width="809" height="802" alt="Screenshot 2026-11-07 120223" src="https://github.com/user-attachments/assets/bd04f765-833e-4b00-8db0-275120f08fdd" />

Here the files named MuseScore-3.7.0.xxx.AppImage are for Linux, x86_64 (Intel 64-bit), aarch64 (Arm, 64-bit), armv7z (Arm, 32-bit), the files named MuseScore-3.7.0.xxx.dmg are for Mac, Apple and Intel and the files named MuseScore-3.7.0.xxx.7z and MuseScore-3.7.0.xxx.paf-exe are for Windows, the latter are PortableApps, both in a x86_64 (Windows, 64-bit) and a x86 (Windows 32-bit) Variant.

To obtain versions other than the latest (like for testing a PR's builds or compare the latest to an older version):
See also https://github.com/musescore/MuseScore/wiki/Downloading-and-running-test-builds, it describes basically the same thing, but does so also for Linux and macOS, just not specificially for MuseScore 3.7 Evolution, same goes for https://musescore.org/en/nightly-builds.

* Navigate to the GitHub Musescore repository [Jojo-Schmitz/MuseScore](../) (well, you're here already) and **login** to GitHub.

* Click on [**Actions**](../actions) to list "All worksflows"
  ![image](../assets/1786669/2ce06e36-9e7b-48f4-8675-b0f4c70b272d)

* Choose a [**3.x** workflow](../actions?query=branch%3A3.x) that has a green tick showing successful completion (unless you fancy testing something that may not work as it should) and that matches your OS.

* Click on the workflow **title** to link to the workflow details page (the below image needs to get updated, there's now only one workflow for all plattforms).
  ![image](../assets/1786669/884e403c-b90a-4514-bca0-076121e98d34)

### Workflow Details (for non-latest versions)

* In the Artifacts area of the workflow details (scroll down the page to see it) click on the 64-bit package (Mu3.7_xxxxxxxxx_Windows_64_3.x) to download it. 
  
  Alternativly there's now also a PortableApp (Mu3.7_xxxxxxxxx_Windows_64_PortableApp_3.x), it is also 64-bit.

  Note 1: For some configurations of Windows the 64-bit version can be problematic (e.g. missing plugins) or not suitable at all (e.g. in a 32-bit Windows 7).
          If this happens, then use the 32-bit package (Mu3.7_xxxxxxxxx_Windows_32_3.x) instead.
          Alternativly there's now also a PortableApp (Mu3.7_xxxxxxxxx_Windows_32 PortableApp_3.x), it is also 32-bit.

  Note 2: The package names will be different for MacOS (Mu3.7_xxxxxxxxx_macOS_Apple_3.x and Mu3.7_xxxxxxxxx_macOS_Intel_3.x]) and Linux (Mu3.7_xxxxxxxxx_Linus_aarch64_3.x, Mu3.7_xxxxxxxxx_Linux_armv7l_3.x and Mu3.7_xxxxxxxxx_Linux_x86_64_3.x). Pick the one matching your computer's operating system and CPU architecture.
  Note 3: All artifacts now use Qt 5.15, unlike 3.x up to 3.6.2, this, among other things like many bug fixes, allows for ECMAScript 7 syntax in plugins.
  Note 4: Naming scheme of the package names may change slighltly at times (e.g. "Mac" vs. "macOS"), so use common sense ;-)


  ![image](../assets/1786669/bece3ae0-1682-4740-87c0-54be2c6cefe9)

* Download the package to the Downloads folder on your computer.
  ![image](../assets/1786669/94d2614c-a115-43fb-a665-512faf38c6f6)

* Extract the **.zip** file to produce a **.7z** file
  ![image](../assets/1786669/ad590b0e-878e-4bd4-bfb1-b15bc46e20cd)
  For the PortableApp extract the **.zip** file or just the a **.exe** file from within that **.zip**.

### Workflow Details (for all versions, here described for Windows only though)

* Extract the **.7z** file to produce a folder with the same name as the **.7z** file
  ![image](../assets/1786669/18b70f32-9739-4a3b-b621-49d995bccb94)
  For the PortableApp run the **.exe** file and override the Windows protection warning.

* Move this new folder to a more suitable location since the downloads folder is typically only used as a staging area.

* Any folder can be used, (e.g. **Program Files**), but not a cloud sync'd folder, (OneDrive, DropBox etc). You may be asked for confirmation.
  ![image](../assets/1786669/d46d2a90-52f1-4357-b437-00d54018ec82)

* The folder contents will look similar to this:
  ![image](../assets/1786669/e4939d5a-dd60-4631-a616-b847af59ed02)

* Open the **bin** folder and locate the **MuseScore3Evo.exe** file (as of June 14, 2026, 11am UTC [4f459ba](https://github.com/Jojo-Schmitz/MuseScore/commit/4f459ba8f39681e478a7352718655c1517d149b4), before that **MuseScore3.exe**, image below not updated though).
  ![image](../assets/1786669/dd63a60e-af06-4621-a90c-4c4e7bb0fb71)
  For the PortableApp open the folder you specified when running the **.exe**.

* Double-click the file to run **MuseScore 3 Evolution**
  ![image](../assets/1786669/1a482da5-82bb-4a0c-9052-ae87206d1b64)
  For the PortableApp double click MuseScorePortable.exe.

* You can make a shortcut on the Windows Start Menu by right-clicking the **.exe** file and then choosing **Pin to Start**
  ![image](../assets/1786669/b88bc324-c5e2-4c1b-8bc5-21868b960620)

***
<a id="note1" href="#note1ref"><sup>*)</sup></a> This page had initialy been written by [@yonah_ag](/yonah-ag), and originally got published on https://sites.google.com/view/musescore-3-evolution/.
