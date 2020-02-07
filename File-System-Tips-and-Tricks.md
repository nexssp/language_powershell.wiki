## Check if file is abosolute

```ps1
if (![System.IO.Path]::IsPathRooted($sourceFile)) {
     $sourceFile = "$($NexssStdout.cwd)/$sourceFile"
}
```