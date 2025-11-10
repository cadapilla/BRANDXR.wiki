Launcher will allow you to manage old, current and new installations of ALVR streamer and allow to automatically install and upgrade to specific ALVR app version on headset


**ALVR Installation**

1. Download alvr_launcher_windows.zip (on Windows) or alvr_launcher_linux.tar.gz (on Linux) from the release [download page](https://github.com/alvr-org/ALVR/releases/latest) and extract into a path that contains only ASCII characters (english only) and has edit permissions without administrator or root rights.
2. Run ALVR Launcher.exe (on Windows) or alvr_launcher_linux/ALVR Launcher (on Linux)
3. Press Add version button
4. For default installation keep channel and version as is and press Install
5. Wait until it finishes downloading, installing (depends on your connection)
6. To install ALVR app on headset, use button Install APK
7. In the list, to open streamer app (PC) press Launch. You will be greeted with a setup wizard. Follow the setup to set the firewall rules and other settings.


**Configure ALVR Launcher**

1. Open the ALVR Launcher.
2. Click the "Launch" button to start the installation wizard.
3. Click "Next" through all wizard steps and select "Finish" at completion.
4, Click "Launch" again, then select "Launch SteamVR" when prompted.


**Configure SteamVR Launch Settings (Mandatory Fix)**

Apply the mandatory fix from the [ALVR Linux Troubleshooting guide](https://github.com/alvr-org/ALVR/wiki/Linux-Troubleshooting) to prevent black screen issues:

1. In Steam, right-click on SteamVR and select "Properties".
2. Navigate to General → Launch Options.
3. Add the following line (adjust path if your Steam installation differs):

```~/.local/share/Steam/steamapps/common/SteamVR/bin/vrmonitor.sh %command%```

4. The yellow warning message in ALVR can help you determine the correct path for your system.

**Establish Headset Connection**

1. Install ALVR on your Quest headset: Download and install the ALVR app from the Meta Quest Store.
2. Re-open the ALVR launcher on your PC.
3. On the headset, open ALVR from the app tray (blue circles on white background logo).
4. When prompted with "open ALVR on your PC and click trust", click "Trust" on your PC. The headset should automatically connect and display mountains in the background, indicating successful SteamVR connection.




**For Reference**
- See [BEHAVIOR1K Documentation](https://behavior.stanford.edu/behavior_components/vr.html#step-1-steam-and-steamvr-installation) 
- See [ALVR Installation Guide](https://github.com/alvr-org/ALVR/wiki/Installation-guide)
