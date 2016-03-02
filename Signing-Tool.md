# Signing NooBaa Executables

## Prereq

In order to sign executable the following is required:

1. Digicert token
2. Install VBox tools on the guest machine 
3. Windows virtual machine. 
   
   **USB setting (VM side):**

   VM main menu->Machine->Settings. 

   Click on Ports, Click on USB.

   check the "Enable USB Controller"

   uncheck "Enable USB 2.0 (EHCI) Controller"
  
  **Windows guest setup**
  1. Download and install [windows sdk 7.1](https://www.microsoft.com/en-us/download/details.aspx?id=8279)
     (select only .net tools, you don't need the rest)
     if it fails, most common problem is old MS VC 2010 redistributes installation. Simply uninstall it and try again. 
  2. install Token drivers from here: [Token drivers](https://www.digicert.com/custsupport/fetch-safenet-driver.php?order_id=00628153) 



## Signup procedure 

`C:\Program Files\Microsoft SDKs\Windows\v7.1\Bin\signtool.exe sign /t http://timestamp.digicert.com /a "c:\path\to\file_to_sign.exe"`

**[Eran has the password] **

## NooBaa Version signing (manually for now) toturial

https://github.com/noobaa/noobaa-core/wiki/Signing-new-version

More information can be found [here](https://www.digicert.com/code-signing/ev-authenticode-certificates.htm)
