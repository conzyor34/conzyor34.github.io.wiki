# Setting a Process priority on Windows 10 and Persisting it

If the executable name is ```Cyperpunk2077.exe``` you can set the process priority to "Above Normal" and persist the change so you don't have to set the priority in process manager every time you run the game.

Just create the following registry key.

```
reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\Cyberpunk2077.exe\PerfOptions" /v CpuPriorityClass /t REG_DWORD /d 6
```