This page is for common issues that you may encounter when using PSVR2Toolkit.

## VRCFT not connecting to PSVR2Toolkit

If you are using the experimental release, older apps (including the VRCFT module) use an older version of the IPC (interprocess communication) protocol. You will need to get the `CAPIApps-<platform>.zip` zip, extract it anywhere you want, and launch `psvr2_toolkit_legacy_ipc_server`. Then you can launch VRCFT or any legacy IPC app.

If you are using 0.2.1 (not experimental), you do not need to use `CAPIApps`. You likely have a firewall issue. Make sure `vrserver.exe` is allowed through the firewall.

## PSVR2 Steam App freezes

This is a known (and intentional) issue with the experimental release. We will later completely replace this app.

## I'm upside down!

Set up your play area. SteamVR will make you upside down in OpenXR apps if you don't.

## I want to setup my play area, but the app and overlay are not working

Use [PSVR2Toolkit.UnitySetup](https://github.com/BnuuySolutions/PSVR2Toolkit.UnitySetup/releases) to setup your play area. You can also set up eye tracking calibration using it.

If you want to use the stock setup app, you will likely have it installed at `C:\Program Files (x86)\Steam\steamapps\common\PlayStation VR2 App\PlayAreaSetup\PlayAreaSetup.exe`

## The passthrough cameras or eye tracking do not work

The PSVR2 uses USB 3.0, which can be prune to bandwidth issues on some motherboards and specific USB ports. Try another USB port and/or reboot the headset. AM4 motherboard users find USB ports that are connected to the CPU instead of the chipset work better for the PSVR2.

## Other issues

If none of these issues above helped or match your problem, please join [our Discord](https://discord.gg/jym8CgJPF3) and ask in our support channels.