```ps1
# Replace native Write-Error message. This will also display param validation messages without stacktrace on function and script 'param'
function Write-Error($message) {
    [Console]::ForegroundColor = 'yellow'
    [Console]::Error.WriteLine($message)
    [Console]::ResetColor()
}
```