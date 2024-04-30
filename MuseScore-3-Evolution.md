# About MuseScore 3.7.0 (a.k.a. MuseScore 3 Evolution)

The last official release of MuseScore 3 was 3.6.2 and this is still available for download from MuseScore's website. MuseScore 4 was released in December 2022 and is being continually developed. Some users still do not feel ready to migrate to MuseScore 4, mainly because of missing features which are important for their work.

Enter MuseScore 3.7.0. This is an on-going, unofficial development of 3.6.2 containing bug fixes and enhancements, including some features back-ported from MuseScore 4. The development of MS3.7.0 is hosted here on GitHub and is largely the work of Jojo Schmitz, a well known contributor to many aspects of the MuseScore project, and it remains fully open source so that other developers can make contributions.

Musescore 3.7.0 can be run alongside Mu3.6.2 and Mu4 (and Mu1 and Mu2) without any problems. Mu3.7.0 and Mu3.6.2 do share their settings.

## Pre-requisites for Installation

* A computer meeting the specification for running 3.6.2. (See [Musescore 3 Installation Guide](https://musescore.org/en/handbook/3/installation))

* An OS which can extract .zip archives and .7z archives.
 -- or ---
 7-Zip File Manager (free, open-source software available from [7-Zip](https://www.7-zip.org/))

* A GitHub account for downloading Musescore 3.7.0 artifacts. (A free account is sufficient).

* Up to date antivirus since this is always a sensible precaution when installing software.

## Installing Musescore 3.7.0

* The procedure is shown for Windows 10 and takes only a few minutes. Other O/S installations are similar.

* Navigate to the GitHub Musescore repository [Jojo-Schmitz/MuseScore](https://github.com/Jojo-Schmitz/MuseScore) (well, you're here already) and **login** to GitHub.

* Click on [**Actions**](https://github.com/Jojo-Schmitz/MuseScore/actions) to list "All worksflows"
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/2ce06e36-9e7b-48f4-8675-b0f4c70b272d)

* Choose a **3.x** workflow (preferably the top-most one) that has a green tick showing successful completion and that matches your OS.

* Click on the workflow **title** to link to the workflow details page.
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/884e403c-b90a-4514-bca0-076121e98d34)

### Workflow Details

* In the Artifacts area of the workflow details click on the 64-bit package (x64) to download it.

  Note 1: This download requires that you are logged in to GitHub.

  Note 2: For some configurations of Windows the 64-bit version can be problematic, (e.g.  missing plugins).
          If this happens then use the 32-bit package (x86) instead.

  Note 3: The package names will be different for MacOS and Linux.

  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/bece3ae0-1682-4740-87c0-54be2c6cefe9)

* Download the package to the Downloads folder on your computer.
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/94d2614c-a115-43fb-a665-512faf38c6f6)

* Extract the **.zip** file to produce a **.7z** file
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/ad590b0e-878e-4bd4-bfb1-b15bc46e20cd)

* Extract the **.7z** file to produce a folder with the same name as the **.7z** file
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/18b70f32-9739-4a3b-b621-49d995bccb94)

* Move this new folder to a more suitable location since the downloads folder is typically only used as a staging area.

* Any folder can be used, (e.g. **Program Files**), but not a cloud sync'd folder, (OneDrive, DropBox etc). You may be asked for confirmation.
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/d46d2a90-52f1-4357-b437-00d54018ec82)

* The folder contents will look similar to this:
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/e4939d5a-dd60-4631-a616-b847af59ed02)

* Open the **bin** folder and locate the **MuseScore3.exe** file.
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/dd63a60e-af06-4621-a90c-4c4e7bb0fb71)

* Double-click the file to run **MuseScore 3 Evolution**
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/1a482da5-82bb-4a0c-9052-ae87206d1b64)

* Optional: Rename **MuseScore3.exe** to distinguish it from MuseScore 3.6.2, for example to **MuseScore 3 Evolution.exe**.

* You can make a shortcut on the Windows Start Menu by right-clicking the **.exe** file and then choosing **Pin to Start**
  ![image](https://github.com/Jojo-Schmitz/MuseScore/assets/1786669/b88bc324-c5e2-4c1b-8bc5-21868b960620)

This page had initialy been written by [@yonah_ag](https://github.com/yonah-ag), and got published on https://sites.google.com/view/musescore-3-evolution/.

# Features

See https://github.com/Jojo-Schmitz/MuseScore/wiki/MuseScore-3-Evolution-Features

# Changelog

See https://github.com/Jojo-Schmitz/MuseScore/wiki/MuseScore-3-Evolution-Changelog

# Issues

See https://github.com/Jojo-Schmitz/MuseScore/issues

* If you find bugs (esp. regressions vs. Mu3.6.2), please report them at https://github.com/Jojo-Schmitz/MuseScore/issues/new/choose.

* If there's a feature or bug fix from Mu4 you're missing in 3.7.0, request them there too, please provide a link to the corresponding PR.

* Bugs and missing feature in Mu4 need to get reported upstream (at least there **first**), at https://github.com/musescore/MuseScore/issues/new/choose.
  Once that's done, it could also get reported/requested here, with an appropropriate link.

# Pull requests

See https://github.com/Jojo-Schmitz/MuseScore/pulls

If you'd like to supply fixes or features, do it there.