List of known problems _(last update 2014-11-09)_:

1. Warning about the Linker's OutputFile property value is shown on each Build. It doesn't harm the build process.
> **Workaround:** Visual Studio doesn't allow empty extensions for produced binaries. Set any extension (like: .exe, .bin, .so) and update the bar-descriptor.xml accordingly and the warning should disappear.

2. Project doesn't compile, when path or binary contains a space.
> **Comment:** This is the limitation of underlying make system. Visual Studio nor GDB doesn't have this problem, so some other functionalities may work. Suggested approach is not to use spaces in names at all.

3. Deployment of an application, could block Visual Studio.
> **Comment:** Please wait until the deployment completes.

4. The bar-descriptor editor removes all comments (#27)
> **Comment:** No workaround for now.

5. Opening any BlackBerry project disables IntelliSense error highlighting.
> **Comment:** Since the extra Qt/Cascades syntax in C++ files breaks IntelliSense parsing of header files, the plugin disables error highlighting. Otherwise almost whole source-code in an application could be red underscored.

6. Sometimes after breakpoint hit in Cascades application **Frame not in module** window is shown instead the source-code.
> **Workaround:** Open 'Threads' window or press the refresh button next to any variable in 'Watch' window.

