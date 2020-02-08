## Powershell 5.1
```ps1
Split-Path -Path "C:\Users\mapoart\.nexss\packages\Id" # C:\Users\mapoart\.nexss\packages
Split-Path -Path "C:\Users\mapoart\.nexss\packages\Id" -Qualifier # C:
Split-Path -Path "C:\Users\mapoart\.nexss\packages\Id" -Leaf # Id
Split-Path -Path "C:\Users\mapoart\.nexss\packages\Id" -IsAbsolute # True
```