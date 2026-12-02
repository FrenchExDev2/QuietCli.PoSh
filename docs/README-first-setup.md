```powershell
winget install --id Redhat.Podman-Desktop
.\scripts\Install-DotNet.ps1 -ContainerRuntime podman
.\scripts\Install-DotNet.ps1 -Channel 11.0 -ActivateSession 
.\scripts\Initialize-Workspace.ps1 -Restore
.\scripts\Build-Workspace.ps1
.\scripts\Invoke-Quiet.ps1 -code { quiet git status } -Companion Git
```