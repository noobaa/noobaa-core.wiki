# Introduction 

Currently we have two machines. Linux machine (http://146.148.16.59:8080/) and Windows machine (http://104.155.69.86:8080/).

The Linux machine is the Master, and the windows machine is the slave.

The starting point is the job http://146.148.16.59:8080/view/Master%20Builds/job/full_build/ which triggers all other jobs.

# Setting windows build machine 

# Requirements

1. Windows machine
2. Visual studio 2015 (C++ community version) - https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409
3. nvm https://github.com/coreybutler/nvm/releases
4. git https://git-scm.com/download/win
5. install jenkins (setup) http://mirror.xmission.com/jenkins/windows/jenkins-1.636.zip
6. install 7zip http://www.7-zip.org/a/7z1510-x64.msi
7. install curl for windows http://www.confusedbycode.com/curl/#downloads
8. install python https://www.python.org/ftp/python/2.7.10/python-2.7.10.amd64.msi
9. install makensis http://prdownloads.sourceforge.net/nsis/nsis-3.0b2-setup.exe?download
10. install openssl (used for node-gyp build) https://slproweb.com/download/Win32OpenSSL-1_0_2d.exe 

# Setup

1. add _C:\Program Files\nodejs;%USERPROFILE%\AppData\Roaming\nvm;_ to system path variable (used for NVM )
2. open cmd as administrator and run:
    >nvm install 4.2.1 32

    >nvm use 4.2.1 32

    >npm install -g node-gyp

3. makensis plugins installation:

* download http://nsis.sourceforge.net/NsJSON_plug-in.

  unzip and 

      copy from NsJSON.zip\Plugins\x86-ansi\* to C:\Program Files (x86)\NSIS\Plugins\x86-ansi

      copy from NsJSON.zip\Plugins\x86-unicode\* to C:\Program Files (x86)\NSIS\Plugins\x86-unicode

* open page http://nsis.sourceforge.net/Base64 and download the **HEADER CODE** to C:\Program Files (x86)\NSIS\Include\Base64.nsh
* copy https://svn.osgeo.org/mapguide/trunk/Installer/Support/NSIS/Include/LogicLib.nsh to C:\Program Files (x86)\NSIS\Include\LogicLib.nsh (in case it doesn't exist by default from some reason).
* open page http://nsis.sourceforge.net/mediawiki/index.php?title=CharToASCII&oldid=4515

copy the part under **Function Code** and add the following line as the first line of C:\Program Files\NSIS\Include\CharToASCII.nsh

> !include LogicLib.nsh

* copy https://drive.google.com/a/noobaa.com/file/d/0B7RUVkW8scLBVlpxbC1VWWdnd2M/view?usp=sharing to the windows machine and double click (it will install the certificate)
* download https://drive.google.com/a/noobaa.com/file/d/0B7RUVkW8scLBbm1MRlRGMzY2WU0/view?usp=sharing and copy to c:\sign
* test with c:\sign\signtool.exe sign /t http://timestamp.digicert.com /a c:\jenkins\workspace\win_agent_remote\build\windows\noobaa-*.exe 

#Jenkins Slave Setup

Add slave on the master machine.
 
use web start as the launch method.

Save

copy the shortcut from the launch button and run it on the slave machine (from IE)

once it's connected, use file->install as a service (requires .net 3.5).
