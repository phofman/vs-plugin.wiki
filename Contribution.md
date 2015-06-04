#Code Contribution
There is only one requirement involved in participation in this code. Since I am continuously pushing parts of this code to [master repository](/blackberry/VSPlugin), you will need to sign some documents first to **become the BlackBerry's [open-source contributor](http://blackberry.github.io/howToContribute.html)** and appear on the [list of approved signatories](http://blackberry.github.io/approvedSignatories.html). After that I won't make any problems accepting the changes, unless I find something in source-code of the pull-request.

Anyway, I am open to hear any improvements you would like to see in this plugin. Make sure to put them on [that list](/phofman/vs-plugin/labels/feature).

#Build requirements

Currently Visual Studio 2010/2012/2013 are supported. Main development is performed under Visual Studio 2012 and so there are all the source files kept. You might also need to install following SDKs:

* [Microsoft Visual Studio Professional 2013 SDK] (http://www.microsoft.com/en-us/download/details.aspx?id=40758)
* [Microsoft Visual Studio Professional 2012 SDK] (http://www.microsoft.com/en-us/download/details.aspx?id=30668)
* [Microsoft Visual Studio Professional 2010 SDK] (http://www.microsoft.com/en-us/download/details.aspx?id=21835)

#Branching
This project contains the following code branches:
 * *master* - obsolete, used to merge with *master* BlackBerry-owned repository
 * *next* - obsolete, used to merge with *next* BlackBerry-owned repository
 * **develop** - main development branch, it's also the source of all public releases

#Adding a feature
1. Fork the **vs-plugin** repository.
2. Make the changes/additions inside your fork.
3. Send a pull request from your fork back to the **vs-plugin** repository.
4. I will review your code and merge. Please try to follow the standard C# coding conventions to keep this proces smooth.

#Reference material
* [Using Microsoft Visual Studio] (https://developer.blackberry.com/native/documentation/core/vs_using_microsoft_visual_studio.html)
* [GDB Commands] (http://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html)


