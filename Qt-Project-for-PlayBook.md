#Info

**Feature available since v3.6 of the plugin**

Yes, that's correct. Even if PlayBook seems to be a quite old product of BlackBerry, I spent some time and captured all information, how to build and deploy Qt applications on it. I prepared own builds of Qt binaries and headers, you can read more about it [here](/phofman/qt/wiki). And later this plugin has been upgraded to fully support building and deployment of this kind of applications.

> Note: Even if all around it says 'PlayBook', it should also nicely run on any BB10 device. It is due to fact that latest version of OS is backward compatible and all old applications should run smoothly.


#Configuration

> Currently Qt-4.8.3 is only supported as this is the last build of Qt4 that supported PlayBook. I will try to add Qt5 and QtMobility builds later.

Procedure to create Qt application targetting BlackBerry simply:

 1. create new project targetting BlackBerry NDK
    > Note: `Qt` folder under `BlackBerry Projects` that will perform initial setup inside Visual Studio 'New Project' wizard

 2. make sure BlackBerry PlayBook 2.0 NDK is active

 3. install required NuGet packages, depending what kind of Qt application you wish to write and missing headers and binaries will be automatically resolved and bar-descriptor.xml updated

#NuGet Packages

Available packages:

1. `codetitans-playbook-qt4-core` - enabled Qt4 headers and adds references to QtCore, QtOpenGL and QtGui; appropriate for basic apps, that have all the UI manually coded in C++

2. `codetitans-playbook-qt4-qml` - enables QML scripting inside the application, installs the `core` part automatically and adds references to QtDeclarative, QtScript, QtNetwork, QtSvg, QtXmlPatterns, QtSql

