# Check Powershell modules path

```ps1
$Env:PSModulePath # Paths of modules

Get-Module -ListAvailable # List of modules

"$PSHome\Modules" # C:\Windows\System32\WindowsPowerShell\v1.0\Modules is reserverd and shouldn't be used for custom modules 

Import-module -name MyModule # import module

```


