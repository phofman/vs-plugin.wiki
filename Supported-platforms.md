##Supported mobile platforms
Both BlackBerry QNX platforms are supported:

* PlayBook running OS 2.0+
* any BB10 device (Z3/Z10/Z30/Q5/Q10/Passport) running OS 10.0+

> The plugin requires separately installed and manually imported (via settings page) PlayBook NativeCore SDK in order to target it.

> To automatically install and use new NDKs released by BlackBerry it's required to have extracted stripped down BBNDK_VS from [releases page](/phofman/vs-plugin/releases/tag/v3.0.1-bbndk).

##Supported desktop platforms
This plugin has been written in a way to work on extreme configurations. It works fine on:

* [Visual Studio 2010 Professional](https://visualstudiogallery.msdn.microsoft.com/91f71ea5-32eb-41f0-8229-cba59c1bfdca) or above
* [Visual Studio 2012 Professional](https://visualstudiogallery.msdn.microsoft.com/de47fd53-e7ae-4bd6-a59a-73a6bf8efae3) or above
* [Visual Studio 2013 Professional](https://visualstudiogallery.msdn.microsoft.com/9a03ae7e-b786-41a7-a63b-dc0d9fe818d2) or above
* [Visual Studio 2013 Community Edition](https://visualstudiogallery.msdn.microsoft.com/9a03ae7e-b786-41a7-a63b-dc0d9fe818d2)!
* [Visual Studio 2015 Professional](https://visualstudiogallery.msdn.microsoft.com/2b21e9d1-a54b-4d58-878f-2d53604e85b1) or above
* [Visual Studio 2015 Community Edition](https://visualstudiogallery.msdn.microsoft.com/2b21e9d1-a54b-4d58-878f-2d53604e85b1)!
* [Visual Studio Express for Windows](/phofman/vs-plugin/releases/latest) (with limited set of features - only edition, compilation and deployment)

The same time it runs on:

* Windows XP (x86)
* Windows 7 (x86/x64)
* Windows 8 (x86/x64)
* Windows 10 (x86/x64)

> However, if you have an i3 or better processor and Windows 8 with Hyper-V installed (needed for example for Windows Phone 8 development), you might experience problems running BlackBerry simulators.

With this set, it should be fairly easy to perform regular development and setup night-shift build machine.

##Minimum requirements

    Microsoft Visual Studio 2010
    Windows XP with .NET Framework 4.0 installed


##Recommended configuration
    Microsoft Visual Studio 2013
    Windows 8.1 x64 with .NET Framework 4.5 installed 