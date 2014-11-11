By default the 'Release' target of the project will try to build non-debug version of the binaries and sign the BAR file. However the BAR file itself is only created, when you try to **Deploy** the project on the device itself.

To succeed you will have to:

1. Register at BlackBerry and obtain the certificates necessary to sign applications ([[Developer Certificates]]). Its status is displayed at top-right corner of the **Signing** tab in plugin's settings.

 ![Signing](images/bb-options-signing-registered.png)

2. Specify password for the certificate. Both ways are supported, ie. when password is just entered or when persistently stored. If anything went wrong, specific error message will explain, what failed.

 ![Signing Failure](images/signing-failed.png)

3. Make sure that the: 'Development mode' and 'Package manifest only' are disabled (set to **No**) in project settings.

 ![Project Settings](images/project-release-settings.png)


