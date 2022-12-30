By default, after installation, PimaxXR becomes your OpenXR runtime. If for some reason, it no longer is (eg: you set SteamVR back as your current OpenXR runtime), you may restore PimaxXR as your runtime.

# Preferred method

1) Open the _PimaxXR Control Center_ (shortcut is on the Desktop and Start Menu)
2) Select PimaxXR as your runtime

<img width="600" alt="image" src="https://user-images.githubusercontent.com/69611560/210118164-b619d939-5ab9-4506-b3e2-536dc34bf42a.png">

# Manual method

1) Open `regedit`
2) Navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\1`
3) Modify `ActiveRuntime` to point to `C:\Program Files\PimaxXR\pimax-openxr.json`

<img width="900" alt="image" src="https://user-images.githubusercontent.com/69611560/210118195-ff51b747-7d14-4bdb-957b-77f3616dc902.png">
