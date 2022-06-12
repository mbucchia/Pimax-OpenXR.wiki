PRIVACY WARNING: The trace may contain some personal information such as your Windows account name (user name) and/or some file paths.

# Preferred method

1) Open the _PimaxXR Control Center_ (shortcut is on the Desktop and Start Menu)
2) Click _Capture trace_ and accept/decline the Privacy Notice
3) Reproduce the crash/issue
4) Back to the _PimaxXR Control Center_ window, click _Stop capture_
5) The folder containing the trace file (`%LocalAppData%\pimax-openxr`) will be automatically opened, and the file is named `PimaxXR.etl`
6) ZIP up the file `PimaxXR.etl` (very important, these files are highly compressible)

# Manual method

1) Open a command line prompt or powershell in **administrator mode** and in a **folder where you have write permissions**
2) Begin recording a trace with the command: `wpr -start "c:\Program Files\PimaxXR\PimaxOpenXR.wprp" -filemode`
3) Leave that command prompt open
4) Reproduce the crash/issue
5) Back to the command prompt, finish the recording with: `wpr -stop PimaxXR.etl`
6) ZIP up the file `PimaxXR.etl` (very important, these files are highly compressible)
