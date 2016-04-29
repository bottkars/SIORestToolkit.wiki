Welcome to the SIORestToolkit wiki!


### Installation

```Powershell
$Uri="https://gist.githubusercontent.com/bottkars/b3f4556abbaf1f5f3b402ab6b87c9d77/raw/install-sioresttoolkit.ps1"
$DownloadLocation = "$Env:USERPROFILE\Downloads"
$File = Split-Path -Leaf $Uri
$OutFile = Join-Path $DownloadLocation $File
Invoke-WebRequest -Uri $Uri -OutFile $OutFile
Unblock-File -Path $Outfile
Set-Location $DownloadLocation
.\install-SIORestToolkit.ps1 -Installpath [replacewithyourdestination]
```