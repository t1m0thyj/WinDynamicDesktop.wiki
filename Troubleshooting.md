## Finding where app is installed

If you are looking for any of the following:
* Error log (`WinDynamicDesktop.exe.log`)
* Settings file (`settings.conf`)
* Themes folder (`themes`)

the folder where these are located will be different depending on how you installed the app:
* Installer - Folder that you chose during the installation process (default location is `%LOCALAPPDATA%\Programs\WinDynamicDesktop`)
* Microsoft Store - Folder where the app package is located (likely `%LOCALAPPDATA%\Packages\38719TimothyJohnson.WinDynamicDesktop_rfarkse4rn21a\LocalState`)
* Portable EXE - Folder where the app EXE is

Note: `%LOCALAPPDATA%` is an environment variable that you can type into File Explorer and it should automatically take you to your Local AppData folder.