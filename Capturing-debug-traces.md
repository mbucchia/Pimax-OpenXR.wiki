PRIVACY WARNING: The trace may contain some personal information such as your Windows account name (user name) and/or some file paths.

1) Open a command line prompt or powershell in **administrator mode** and in a **folder where you have write permissions**
2) Begin recording a trace with the command: `wpr -start "c:\Program Files\Pimax-OpenXR\PimaxOpenXR.wprp" -filemode`
3) Leave that command prompt open
4) Reproduce the issue
5) Back to the command prompt, finish the recording with: `wpr -stop PimaxXR.etl`
6) ZIP up the file `PimaxXR.etl` (very important, these files are highly compressible)
