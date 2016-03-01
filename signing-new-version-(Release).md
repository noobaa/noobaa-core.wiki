1. Download the package from Jenking MDserver job. 
2. unzip the package. 
3. Copy the executables from noobaa-core/build/public to the windows machine
4. run the sing tool:  
"c:\Program Files\Microsoft SDKs\Windows\v7.1\Bin\signtool"  sign /t http://timestamp.digicert.com /a <NOOBAA_XXXXX>.exe
5. type the password - the place where it all started
6. Copy the signed executables to noobaa-core/build/public 
7. (on mac) export COPYFILE_DISABLE=true
8. tar -zcvf <package>.tar.gz noobaa-core


