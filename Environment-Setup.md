After installation you might need to do some extra steps, that will configure your environment and let you compile, package, sign and debug applications on BlackBerry OS powered devices. Let's try to list them here.

The VSIX package (check: [[Installation]]) will create a **BlackBerry** main menu, next to the Tools inside Visual Studio. Click Options to be moved directly to dedicated UI, that will let you examine every detail of the plugin.

![Top Menu](images/bb-top-menu.png)

> Plugin doesn't start automatically. You must open any project or click any command from that menu to make it happen. Otherwise all dynamic lists (of installed NativeCore SDKs, devices and simulators) could appear empty.


# 1. Examine the list of NativeCore SDKs and select an active API Level

![API Levels](images/bb-options-api-levels.png)

Although the plugin tries to search for already installed SDKs, you might want to install a new one. Click the **Install** button next to the proper version. Note that you can only uninstall SDKs downloaded using the plugin. All the other ones will have the action button disabled. The screen above displays full info about selected SDK, where you can verify paths of it, as well as supported devices and permissions.

![New SDK](images/add-ndk-bbndk-vs.png)

> If you don't have 'bbndk_vs' installed and set on General tab, the list of possible actions will be limited. You can only add existing SDKs from desired location.

![New SDK without bbndk_vs](images/add-ndk.png)

![Custom SDK](images/add-ndk-custom.png)

# 2. Add target devices

> Each device must have **Development Mode** enabled and the debug-token installed with matching device's PIN.

![Target Devices](images/bb-options-targets.png)

![New Target Device](images/add-device.png)

New device dialog allows for testing the connectivity. In case of any problems they will be displayed instantly. If the connection succeeds, it will also suggest the name, based on read the target device identification.

# 3. Upload debug-token

Click the right-bottom button on **Targets** tab to:
 * create
 * renew
 * remove
 * upload the debug-token onto selected devices.

![Debug Token](images/debug-token-upload.png)
