# PSADT & Microsoft Intune Packaging Portfolio

Dieses Repository dokumentiert standardisierte Windows-Softwarepakete auf Basis des **PowerShell App Deployment Toolkits (PSADT v4.1.8)** fuer das Enterprise Endpoint Management mit **Microsoft Intune** (Win32 App Packaging).

## Enthaltene Pakete

| Paket | Version | Architektur | Installer-Typ | Status |
| :--- | :--- | :--- | :--- | :--- |
| **7-Zip** | 26.06 | x64 | MSI | Getestet auf Windows 11 Pro (VM) |

## Intune Win32 App Konfiguration (Beispiel: 7-Zip)

- **Install Command:** `Invoke-AppDeployToolkit.exe -DeploymentType Install -DeployMode Silent`
- **Uninstall Command:** `Invoke-AppDeployToolkit.exe -DeploymentType Uninstall -DeployMode Silent`
- **Install Behavior:** `System`
- **Detection Rule (Datei):** Pfad `C:\Program Files\7-Zip` | Datei `7zFM.exe`

## Lokaler Test-Workflow (Lab-VM)

1. **Interaktiver Test:** `pwsh.exe -ExecutionPolicy Bypass -File .\Invoke-AppDeployToolkit.ps1 -DeploymentType Install -DeployMode Interactive`
2. **Silent Deinstallation:** `pwsh.exe -ExecutionPolicy Bypass -File .\Invoke-AppDeployToolkit.ps1 -DeploymentType Uninstall -DeployMode Silent`
3. **Silent Installation:** `pwsh.exe -ExecutionPolicy Bypass -File .\Invoke-AppDeployToolkit.ps1 -DeploymentType Install -DeployMode Silent`

---

**Autor:** Nermin Kamber | **Fokus:** Modern Workplace & Endpoint Engineering (Intune, PowerShell, PSADT)
