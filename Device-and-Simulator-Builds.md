Yet another great feature of this plugin is the support of both target types: the **simulator** and **device**. The biggest difference in meaning is that simulator works only in VMware environment (VMPlayer on Windows and Mac) and is based on *x86* architecture. While native device requires a real hardware and utilizes *ARM* (armle-v7). Both can be accessed via the same set of tools (only simulator doesn't need a password set).

> Visit the [[Environment Setup]] section, to configure the access to targets and download NDKs, to have the compilation, deployment and debugging support.

Unfortunately there is one big problem with simulator - you can not have VMPlayer and Hyper-V on Windows 8.1 running simultaneously. VMPlayer might simply reject installation, requiring Hyper-V to be uninstalled first. That complicates test scenarios, where dedicated guest Windows machine with pre-configured software running under Hyper-V would like to talk to the simulator. Or, if you try to develop Windows Phone and BB10 at the same time. Of course it's possible to install Hyper-V after installation of VMPlayer, but it will lead to set of constant VM crashes and other random OS instabilities, so is highly not recommended.

# The old days
The previous versions of the plugin (i.e. pre 3.x versions) released originally by BlackBerry supported also those two types of builds. It was done mostly via two different platforms, that developer had to add into the project. One called **BlackBerry** and another **BlackBerrySimulator**. Since it generated enormous MSBuild code duplication, this approach has been abandoned and is now discontinued.

# The new days
The latest approach is to use the project settings to drive, how to build and deploy the project. By default, when new project is created it is already pre-configured to be using device. The decision to do it this way was based on a simulator limitation mentioned above.

For the BlackBerry OpenGL project the default configuration might look like following:
![Project Default Config](images/project-build-default.png)

The BlackBerry plugin uses a mix of **MSBuild** and **makefile system** to perform all kids of builds. That's why there are two important properties that play a key-role in this process. One is 'Makefile Active Target'. It describes, what info should be sent to the makefile, to inform it about the target type. The 'Target CPU' helps the MSBuild part to make respective decisions, while progressing with the build and deployment.

> For OpenGL applications it is safe to leave 'all' as 'Makefile Active Target' and only change the 'Target CPU' from 'Device' to 'Simulator' to drive the output architecture. It works since the plugin has a full control and creates the whole makefile file itself for current project, each time build is requested. It doesn't rely on any recursive makefiles embedded inside the NDK (as Cascades do), so MSBuild can instruct owned makefile respectively.

# Cascades
The story becomes a bit more challenging for Cascades applications. They require some localization and Qt (.moc) files processing before the compilation. That's why this project type compilation is based on .pro files and totally different targets for *makefile*. This time instead of 'all', *makefile* requires to receive 'Device-Debug' | 'Device Release' | 'Simulator-Debug' argument. Those values are hardcoded deeply inside the NDK and it's impossible to change them. Beside that keeping them like that, makes the plugin fully compatible with Momentics.

Settings for the device build can look like following:
![Cascades Device Config](images/project-build-cascades-device.png)


And similarly for the simulator:
![Cascades Simulator Config](images/project-build-cascades-simulator.png)


# Advanced config
**Always** remember about the outcomes. There are 3 settings, that must point to valid (and the same) location, to have the application correctly build, verified, then packaged and deployed.

Notice that each time 'Target CPU' is changed, the **Output Directory** changes accordingly. It has a platform-specific prefix (plus also 'arm/o.le-v7-g', 'arm/o.le-v7' and 'x86/o-g' folders are used in replace). Makefile should always produce binaries into this directory, to have them picked up correctly by MSBuild along. At the end, the *bar-descriptor.xml* must point to the same location, when it is expected to create a bar file to deploy on the device.

# Custom makefiles
Finally, project builds also support totally custom makefiles. In this mode, nothing is created by the plugin. It tries to invoke makefile inside the project's folder. Change the 'Application Type' property value to 'Custom makefile' to achieve that effect. In this mode, you can specify any text a the makefile's target.
