```PowerShell
# Run Powershell (Administrator) on the Hyper-V host for Nested Virtualization in Hyper-V guest
get-vm -Name "MyUbuntuVM" | Stop-VM
Set-VMMemory -VMName "MyUbuntuVM" -DynamicMemoryEnabled $false
Set-VMProcessor -VMName "MyUbuntuVM" -ExposeVirtualizationExtensions $true
Get-VMNetworkAdapter -VMName "MyUbuntuVM" |Set-VMNetworkAdapter -MacAddressSpoofing on
get-vm -Name "MyUbuntuVM" | Start-VM
```