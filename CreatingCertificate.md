### Creating the code-signing certificate

Every updates published in Wsus will be signed by the server. Hence, you need to provide a code-signing certificate.
* If you don't have a Root Certificate authority, WPP can generate a self-signed certificate.   
 1. Go to "Tools" -> "Certificate"   
![Tools_Certificate](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_Menu.png)   

 2. Click on "Generate the certificate". You need to run WPP on the Wsus server and with administrative privileges.   
![Certificate_Window](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_CertWindow.png)   

 3. Once the certificate have been generate, click on the "Save the certificate" button to record the file onto the disk. (You will need it in the next step).

* If you already have a code-singing certificate, then enter the Certificate password into the “password” field and click on the "Load a certificate…" button. To be able to load a certificate, you must run WPP on the Wsus server. (You will have to provide a .pfx file).   

On the Wsus server, open mmc.exe and add the "Certificate" snappin (local computer).
If the operation succeed, you should see the certificate into « Certificate » snappin .



[Publishing an EXE File](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnExe)   
[Publishing a MSI file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsi)   
[Publishing a MSP file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsp)   