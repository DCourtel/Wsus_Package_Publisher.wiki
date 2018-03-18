### Creating the code-signing certificate

Every updates published in Wsus will be signed by the server. Hence, you need to provide a code-signing certificate.
* If you don't have a Root Certificate authority, WPP can generate a self-signed certificate.   
 1. Go to "Tools" -> "Certificate"   
![Tools_Certificate](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_Menu.png)   

 2. Click on "Generate the certificate". You need to run WPP on the Wsus server and with administrative privileges.   
![Certificate_Window](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_CertWindow.png)   

 3. Once the certificate have been generate, click on the "Save the certificate" button to record the file onto the disk. (You will need it in the next step).

* If you already have a code-singing certificate, then enter the Certificate password into the "password" field and click on the "Load a certificate…" button. To be able to load a certificate, you must run WPP on the Wsus server. (You will have to provide a .pfx file).   

On the Wsus server, open mmc.exe and add the "Certificate" snappin (local computer).
If the operation succeed, you should see the certificate into « Certificate » snappin .

![Verifying Certificate](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreatteCertificate_Verifying.png)   


***

Once the certificate have been created, you have to distribute it to client computers by GPO.
* Case you use the Wsus self-signed certificate :   
The certificate have to be distribute both to the "Trusted Root Certification Authorities" and "Trusted Publishers" certificates folder.
* Case you provide your own certificate :   
You only have to distribute the certificate to the "Trusted Publishers" certificates folder.
The certificate of the Authority that had generated the Code Signing Certificate should already be present in the "Trusted Root Certification Authorities" (if the root authority is integrated into AD).   

**You can distribute the Certificate by GPO** :   
The Certificate used to sign package must be put in the "Trusted Publishers".
The Certificate of the issuer (the same than above if you are using a self-signed certificate), must be put in the "Trusted Roots Certification Authorities".   

![Distribute Cert by Gpo](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_Gpo.png)

**You can check on clients** :   
Look in "Local Computer" Stores.
You should see the certificate in the "Trusted Roots Certification Authorities" and in the "Trusted Publishers".   

![Verifying Cert on Clients](https://github.com/DCourtel/Wsus_Package_Publisher/blob/master/docs/images/CreateCertificate_VerifyingClient.png)   

**Tell Computers to install Locally Publish Updates** :   
In the GPO you use to set your computers, set the option “Allow signed content from intranet Microsoft update service location” to "enable".


[Publishing an EXE File](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnExe)   
[Publishing a MSI file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsi)   
[Publishing a MSP file](https://github.com/DCourtel/Wsus_Package_Publisher/wiki/PublishingAnMsp)   