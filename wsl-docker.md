```cmd
wsl --export OracleLinux_9_5 OracleLinux_9_5.tar
wsl --unregister OracleLinux_9_5

wsl --import OracleLinux_9_5 F:\wsl\OracleLinux_9_5 C:\tmp\OracleLinux_9_5.tar


"Docker Desktop Installer.exe" install --installation-dir="D:\euler\docker\docker" --windows-containers-default-data-root="D:\euler\docker\container-data" --wsl-default-data-root="D:\euler\docker\wsl-data"
```
