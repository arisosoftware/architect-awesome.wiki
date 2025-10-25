Welcome to the architect-awesome wiki!
# Requires: Run as Administrator

Write-Host "=== Enabling LAN File Sharing for Win10/Win11 ===" -ForegroundColor Cyan

# --- 1. Start necessary services ---
$services = @(
    "FDResPub",    # Function Discovery Resource Publication
    "FDResProv",   # Function Discovery Provider Host
    "SSDPSRV",     # SSDP Discovery
    "upnphost"     # UPnP Device Host
)

Write-Host "`n[+] Starting discovery-related services..."
foreach ($svc in $services) {
    $s = Get-Service -Name $svc -ErrorAction SilentlyContinue
    if ($null -ne $s) {
        if ($s.Status -ne "Running") {
            Start-Service $svc
            Set-Service $svc -StartupType Automatic
            Write-Host "  → $svc started"
        } else {
            Write-Host "  → $svc already running"
        }
    } else {
        Write-Warning "Service $svc not found"
    }
}

# --- 2. Enable firewall rules ---
Write-Host "`n[+] Enabling firewall rules..."
netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=yes
netsh advfirewall firewall set rule group="Network Discovery" new enable=yes

# --- 3. Enable SMB protocols ---
Write-Host "`n[+] Enabling SMB1 and SMB Direct..."
Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart -ErrorAction SilentlyContinue
Enable-WindowsOptionalFeature -Online -FeatureName SMBDirect -NoRestart -ErrorAction SilentlyContinue

# --- 4. Create and share folder ---
$folderPath = "C:\SharedFolder"
if (-Not (Test-Path $folderPath)) {
    New-Item -ItemType Directory -Path $folderPath | Out-Null
    Write-Host "  → Created folder: $folderPath"
} else {
    Write-Host "  → Folder already exists: $folderPath"
}

# Grant Everyone full control
icacls $folderPath /grant Everyone:(OI)(CI)F /T | Out-Null

# Share folder
$shareName = "SharedFolder"
if (!(Get-SmbShare -Name $shareName -ErrorAction SilentlyContinue)) {
    New-SmbShare -Name $shareName -Path $folderPath -FullAccess Everyone
    Write-Host "  → Folder shared as \\$env:COMPUTERNAME\$shareName"
} else {
    Write-Host "  → SMB Share $shareName already exists"
}

Write-Host "`n✅ LAN sharing setup completed. You may need to reboot for full effect." -ForegroundColor Green
Write-Host "Shared folder path: \\$env:COMPUTERNAME\$shareName"
