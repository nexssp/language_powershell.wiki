## Set Repository as trusted

```ps1
Set-PSRepository PSGallery -InstallationPolicy Trusted
```
## Check if module is installed

```ps1
If(-not(Get-InstalledModule WindowsCompatibility -ErrorAction silentlycontinue)){
    Install-Module WindowsCompatibility -Confirm:$False -Force
}
```

## Uninstall Module

```ps1
Uninstall-Module -name WindowsCompatibility
Get-InstalledModule -Name WindowsCompatibility | Uninstall-Module
```

