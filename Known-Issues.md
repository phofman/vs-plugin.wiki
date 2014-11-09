List of known problems _(last update 2014-11-09)_:

1. Warning about the Linker's OutputFile property value is shown on each Build. It doesn't harm the build process.
> **Workaround:** Visual Studio doesn't allow empty extensions for produced binaries. Set any extension (like: .exe, .bin, .so) and update the bar-descriptor.xml accordingly and the warning should disappear.

2. The following features are not yet supported in the plugin:
 * value modification of local variables from the Locals Debug Window
 * breakpoint filters
 * listing target application modules

3. Project doesn't compile, when path or binaries contain a space.
> **Comment:** This is the underlying make system limitation. Visual Studio, nor GDB doesn't have this problem and should work, if you only attach to process.

4. Deployment of an application, could block Visual Studio.
> **Comment:** Please wait until the deployment completes.

5. The bar-descriptor editor removes all comments (#27)
> **Comment:** No workaround for now.

