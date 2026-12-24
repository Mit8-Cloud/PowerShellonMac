# Mac - PowerShell Remote Connection to Windows VM

A log of connecting a personal Mac to a Windows 11 Pro VM via PowerShell and OpenSSH.

## Environment
* **Host:** Mac (Golden Gate)
* **Guest VM:** Windows 11 Pro

## Challenges
* macOS does not support `WinRM` natively, so remote commands like `Get-Service` do not work out of the box.
* Using `OpenSSH` provides a much smoother remote connection experience from a Mac.
* The Windows account on the VM was linked only to Azure (cloud), whereas a **local account** is required for remote connections.
* The Windows Firewall on the VM initially blocked incoming remote connections.

## Steps to Resolve
1. **Install OpenSSH** on both the Mac and the Windows VM.
2. **Create a local user account** on the Windows VM.
3. **Temporarily disable the firewall** on the VM to isolate connection issues, and verify the initial connection.
4. **Configure a firewall rule** on the VM to allow incoming SSH connections (Port 22), then re-enable the firewall.
5. **Connect via OpenSSH** from the Mac to verify everything works properly.
