# Description
This script is designed to automate the installation and uninstallation of the Microsoft Teams (MSTeams) client. It accepts two switch parameters, "-install" and "-uninstall," and logs the installation and uninstallation events to the Windows Application Event Log. The script also checks the existence of the MSTeams application before attempting to install it.

# Parameters
-Install: A switch parameter used to initiate the installation of the Microsoft Teams client. If specified, the script will attempt to install Teams.
-Uninstall: A switch parameter used to initiate the uninstallation of the Microsoft Teams client. If specified, the script will attempt to uninstall Teams.
$args: A parameter that allows for the passing of additional arguments, if needed.
Logging Initialization
The script initializes logging by creating a custom event log source named "Teams Deployment" under the Application log. It checks if the source already exists and creates it if necessary.

powershell
Copy code
# LOGGING INITIALIZATION
$logSource = "Teams Deployment"
if (![System.Diagnostics.EventLog]::SourceExists($logSource))
{
    New-Eventlog -LogName Application -Source $logSource
}
# Installation
If the -Install switch is used, the script checks if the Microsoft Teams application is already installed. If it is not installed, the script executes the Teams installer located at "\PATH\TO\SHARED\FOLDER\Teams\teamsbootstrapper.exe -p". It then logs the installation event in the Application Event Log.

powershell
Copy code
If ($Install)
{
    try
    {
        if($AppXStatus -eq $null)
        {
            \\PATH\TO\SHARED\FOLDER\Teams\teamsbootstrapper.exe -p
            Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 100 -Message "The new Teams client has been successfully installed."
        }
        else
        {
            Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 100 -Message "The new Teams client was installed earlier."
        }
    }
    catch [exception]
    {
        Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 102 -Message "An error occurred while installing Teams client."
    }
}
# Uninstallation
If the -Uninstall switch is used, the script checks for the existence of the Microsoft Teams application and, if found, uninstalls it using the Remove-AppxPackage cmdlet. It then logs the uninstallation event in the Application Event Log.

powershell
Copy code
If ($Uninstall)
{
    try
    {
        Get-AppxPackage MSTeams -AllUsers | Remove-AppxPackage -AllUsers
        Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 101 -Message "The new Teams client has been successfully removed."
    }
    catch [exception]
    {
        Write-Eventlog -LogName Application -Source $logSource -EntryType Information -EventId 103 -Message "An error occurred while uninstalling Teams client."
    }
}
Usage
To install Microsoft Teams, run the script with the -Install switch.

powershell
Copy code
.\Script.ps1 -Install
To uninstall Microsoft Teams, run the script with the -Uninstall switch.

powershell
Copy code
.\Script.ps1 -Uninstall
The script will log the events in the Windows Application Event Log for reference and troubleshooting.