# Description
This script is designed to automate the creation of a desktop shortcut for the Microsoft Teams application in a work or school environment. The script checks whether the desktop shortcut already exists and whether the Microsoft Teams app is installed using the AppX framework. It also logs relevant events to the Windows Application Event Log.

# Usage
The script performs the following actions:

Checks for the existence of a custom event log source named "Teams Deployment" and creates it if it does not already exist.
Retrieves the current user's username from the Windows environment variables.
Defines the source path of the Microsoft Teams shortcut and the destination path where the shortcut should be copied.
Checks if the shortcut already exists on the user's desktop.
Checks if the Microsoft Teams app is installed using the AppX framework.
Logging Initialization
The script begins by checking for the existence of a custom event log source named "Teams Deployment." If the source does not exist, it creates the source under the Application log. This source is used for logging events related to the script's activities.

```PowerShell
$logSource = "Teams Deployment"
if (![System.Diagnostics.EventLog]::SourceExists($logSource))
{
    New-Eventlog -LogName Application -Source $logSource
}
```
# User and File Paths
$username: Retrieves the current user's username from the Windows environment variables.
$sourcePath: Specifies the source path of the Microsoft Teams shortcut, which may be a network location.
$destinationPath: Specifies the destination path where the shortcut should be copied, which is typically the user's desktop.
Shortcut Existence Check
The script checks if the Microsoft Teams shortcut already exists on the user's desktop using the Test-Path cmdlet. If the shortcut does not exist and the Microsoft Teams app is installed, the script proceeds to copy the shortcut to the user's desktop.

```PowerShell
$shortcutExists = Test-Path -Path "$destinationPath\Microsoft Teams (work or school).lnk"
$AppXStatus = Get-AppxPackage MSTeams

try
{
    if ($shortcutExists -eq $false -and $AppXStatus -ne $null)
    {
        Copy-Item $sourcePath $destinationPath -Force
        Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 100 -Message "Teams shortcut has been copied to the Desktop."
    }
    else
    {
        # The shortcut already exists or the Teams app is not installed.
        Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 100 -Message "The shortcut already exists or the Teams app is not installed."
    }
}
catch [exception]
{
    Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 104 -Message "An error occurred while creating the shortcut."
}
```
# Notes
Ensure that the $sourcePath points to the correct location of the Microsoft Teams shortcut on your network.
The script only copies the shortcut if it does not already exist on the user's desktop and the Microsoft Teams app is installed. It logs relevant events based on the outcome of these checks.



