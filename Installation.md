# !! PLEASE READ THE WHOLE PAGE BEFORE CONTINUING, YOU WILL BE LAUGHED AT IF YOU IGNORE STEPS AND COMPLAIN TO US ABOUT ISSUES !!

## !! NOTE THAT [JAILBREAKING YOUR HEADSET](https://github.com/BnuuySolutions/PSVR2Toolkit/wiki/Jailbreaking-your-headset) IS ENTIRELY OPTIONAL, IT IS ONLY REQUIRED IF YOU WANT TO USE HEADSET VIBRATION AND EYE-TRACKING CAMERA FEED (THE BUILT-IN EYE TRACKING AND CALIBRATION DOES NOT REQUIRE JAILBREAKING) !!

# Prerequisites

- [PlayStation VR2 App from Steam](https://store.steampowered.com/app/2580190/PlayStationVR2_App/)
- The latest (experimental) release of [PSVR2Toolkit](https://github.com/BnuuySolutions/PSVR2Toolkit/releases/tag/v1.0.0-experimental-4)
  - For Windows, download both `PSVR2TK-win64-Windows.zip` and `CAPIApps-Windows.zip` (and extract it).
  - For Linux, download both `PSVR2TK-win64-Ignition.zip` and `CAPIApps-Linux.zip` (and extract it).
- The latest release of [PSVR2Toolkit.UnitySetup](https://github.com/BnuuySolutions/PSVR2Toolkit.UnitySetup/releases) (download `PSVR2Toolkit.UnitySetup-Windows.zip` for Windows or `PSVR2Toolkit.UnitySetup-Linux.zip` for Linux, and extract it).

If you are using Linux, please read more about [Linux support here](https://github.com/BnuuySolutions/PSVR2Toolkit/wiki/Linux-support). Please note that this page is primarily targeted towards Windows users. Although we fully support Linux, due to how many variables different Linux distros/WMs/DEs have, you will have to substitute Windows parts of this page for your own Linux setup. Sorry!

# Installation of PSVR2Toolkit SteamVR Driver

1. First, make sure SteamVR and the Playstation VR2 App are closed. You may also have to close Steam too.
2. In File Explorer, go to `C:\Program Files (x86)\Steam\steamapps\common\PlayStation VR2 App\SteamVR_Plug-In\bin\win64`
3. Rename `driver_playstation_vr2.dll` to `driver_playstation_vr2_orig.dll` (**IT MUST BE CALLED "driver_playstation_vr2_orig.dll", DO NOT RENAME IT TO ANYTHING ELSE, IT MUST BE EXACTLY THAT**)
    - Be sure to have file extensions enabled.
4. Extract the contents of `PSVR2TK-win64-Windows.zip` (or PSVR2TK-win64-Ignition.zip if you are on Linux) to `C:\Program Files (x86)\Steam\steamapps\common\PlayStation VR2 App\SteamVR_Plug-In\bin\win64`
    - The contents of the folder should now look like this:
        - driver_playstation_vr2.dll
        - driver_playstation_vr2_orig.dll
        - libcrossipc.dll
        - libusb-1.0.dll
        - psvr2_toolkit_capi.dll
    - Linux will have additional .so files:
        - libcrossipc.so
        - psvr2_toolkit_capi.so
    - The `.gitignore` file can be deleted if you wish, as it does nothing.
5. You can now launch SteamVR. Dialogs should no longer appear and you should see "Night Mode" as an option in SteamVR VR settings.

# CAPI Apps

There are some utilities are provided in the CAPIApps zip in [the PSVR2Toolkit release](https://github.com/BnuuySolutions/PSVR2Toolkit/releases/tag/v1.0.0-experimental-1):
- psvr2_toolkit_legacy_ipc_server: Provides legacy IPC support for apps like the PSVR2Toolkit.VRCFT module
- psvr2_toolkit_capi_test: Allows you to look at CAPI data and send commands such as enabling adaptive triggers, HMD rumble (when jailbroken), and more

# Installation of PSVR2Toolkit Baballonia Module

**You need to have your headset jailbroken. [See instructions here](https://github.com/BnuuySolutions/PSVR2Toolkit/wiki/Jailbreaking-your-headset).**

1. Get the latest release [here](https://github.com/BnuuySolutions/PSVR2Toolkit.Baballonia/releases)
2. Extract the contents of `PSVR2Toolkit.Baballonia.zip` to `C:\Program Files (x86)\Steam\steamapps\common\Baballonia\Modules` (or equivalent)
3. Launch Baballonia
4. You will need to set camera address for both left and right to `http://127.0.0.1` and then select the PlayStation VR2 backend
<img width="335" height="350" alt="image" src="https://github.com/user-attachments/assets/e66326d0-5ecf-4f9c-bd59-2d8c664dd220" />


Requires [Project Babble: Baballonia](https://store.steampowered.com/app/4091970/Project_Babble_Baballonia/)
