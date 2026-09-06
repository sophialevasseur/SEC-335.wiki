## Kali Machine: 
1. On your Kali machine, download the winpeas via the github link
    * [WinPEAS.ps1 script](https://github.com/peass-ng/PEASS-ng/blob/master/winPEAS/winPEASps1/winPEAS.ps1)

## Windows Machine: 
2. Turn off your firewall on Windows Defender so it doesn't interfere with the download process. 
3. As a non-admin run the command
    * `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser`
    * `Set-MpPreference -DisableRealtimeMonitoring $true`
4. Run the WinPEAS script via an admin powershell tab
    * 