#Overview
It's not a secret anymore. Plugin stores all the data that binds together the features inside the Visual Studio and MSBuild in system registry. The location is as follows:

    HKCU/Software/BlackBerry/VSPlugin

> There is also info about 'added NDKs', but this is saved on a disk next to the [developer certificate location](http://developer.blackberry.com/air/documentation/backup_restore_keys_cmd_ms_2010868_11.html) (in VSPlugin subfolder).

#Porting settings from previous versions

Original BlackBerry plugin (i.e. versions 1.0 Gold and 2.0 Gold) kept own data at:

    HKCU/Software/BlackBerry/BlackBerryVSPlugin

It is enough to rename the last part of this path to VSPlugin and whole porting is done. Plugin should work smoothly as new version supports the old field names.

#Fields

Name | Type | Default Value | Description
--- | --- | --- | ---
CachedAuthorID | string | | Cached value of AuthorID field from debug-token; used when creating new projects to populate in bar-descriptor.xml
CachedAuthorName | string | | Cached value of Author field from debug-token
certificate | string | author.p12 | Name of the developer's certificate file
CSKPass| string | | Password to the local developer certificate's database
device_IP | <ip> as string | | IP of currently selected target device to deploy to
device_name | string | | Name of currently selected target device
device_password | string | | Password of currently selected target device
devices | multi-string | | Set of 4-lines descriptors of all defined devices inside Visual Studio; lines define: name, type (device or simulator), IP and password of each device
JavaHomePath | string | Java found inside bbndk_vs | Define the path, where Java for x86 can be found for BlackBerry QNX-tools
NDKFamilyType | enum | phone | Type of currently selected NDK; possible values: phone or tablet; introduced to help limit some features not available in PlayBook NDK
NDKHostPath | string | | Path to host-tools of currently selected NDK
NDKRemotePath | string | | Path to currently selected Runtime Libraries
NDKTargetPath | string | | Path to target-tools of currently selected NDK
QNXToolsPath | string | $(ProgramFiles32)\MSBuild\BlackBerry\QnxTools\bin | Location of QNX-tools used to package, sign and upload BAR files
simulator_IP | <ip> as string | | IP of currently selected simulator
simulator_name | string | | Name of currently selected simulator
simulator_password (obsolete) | string | | Password of currently selected simulator
VSNDKPath | string | %SystemDrive%\bbndk_vs | Path to bbndk_vs folder location
VSNDKConfigPath | string | %VSNDKPath%\..\qconfig | Path to the configuration folder of the bbndk_vs

