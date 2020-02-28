```ps1

# Replace native Write-Error message
function Write-Error($message) {
    [Console]::ForegroundColor = 'yellow'
    [Console]::Error.WriteLine($message)
    [Console]::ResetColor()
}

# Revert back to the native function
Remove-Item function:Write-Error
```