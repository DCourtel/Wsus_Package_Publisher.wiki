### Creating the code-signing certificate

Every updates published in Wsus will be signed by the server. Hence, you need to provide a code-signing certificate.
* If you don't have a Root Certificate authority, WPP can generate a self-signed certificate.   
 1. Go to "Tools" -> "Certificate"   
![Tools_Certificate](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_Menu.png)   

 2. Click on "Generate the certificate". You need to run WPP on the Wsus server and with administrative privileges.   


* If you have a Root Certificate authority, issue a Code-signing certificate and load it with WPP.



[Publishing an EXE File](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnExe)   
[Publishing a MSI file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsi)   
[Publishing a MSP file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsp)   