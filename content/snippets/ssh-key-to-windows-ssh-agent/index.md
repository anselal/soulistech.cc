---
title: "How to Add an SSH Key to Windows `ssh-agent` (So It Persists Across Reboots)"
date: 2026-12-23
draft: false
description: "ssh-agent"
tags: ["snippet", "ssh"]
---

If you use SSH from Windows Command Prompt or PowerShell, adding your private key to the built-in Windows **OpenSSH Authentication Agent (`ssh-agent`)** saves you from typing `-i C:\path\to\key` or re-entering your passphrase on every connection.

Unlike Linux and macOS—where keys loaded into `ssh-agent` are usually cleared after a logout or reboot—the Windows `ssh-agent` service stores added keys securely under your user profile and **keeps them loaded across reboots**.

## Prerequisites

Make sure the Windows **OpenSSH Client** is installed. You can check by running `ssh -V` in Command Prompt or PowerShell.

If Windows says the `ssh-agent` service doesn't exist in Step 1, install **OpenSSH Client** from **Settings → System → Optional features** (on older Windows 10 versions, look under **Settings → Apps → Optional features**).

---

## Step 1: Enable and Start the `ssh-agent` Service

By default, the `ssh-agent` service is disabled on Windows. Open **PowerShell as Administrator** and run:

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

Verify that it is running:

```powershell
Get-Service -Name ssh-agent
```

The `Status` column should display `Running`. You only need to do this step once.

---

## Step 2: Check Private Key Permissions (If Needed)

Windows OpenSSH rejects private keys that are readable by other users. This happens most often when you store keys on a secondary drive or outside `C:\Users\<YourUser>\.ssh\`.

If you hit a **"Permissions are too open"** error in Step 3, restrict access to your own account by running this in a regular PowerShell window (replace the path with your actual key file):

```powershell
icacls "C:\path\to\your_private_key" /inheritance:r /grant:r "$(whoami):F"
```

> **Note:** Run this on the individual private key file—not on a parent folder. If you prefer a GUI, right-click the key file → **Properties → Security → Advanced**, disable inheritance, remove extra groups like `Users` or `Authenticated Users`, and leave only your own account (plus `SYSTEM`/`Administrators` if desired).

---

## Step 3: Add Your SSH Key

Open a normal **Command Prompt** or **PowerShell** window (Administrator is **not** required here) and add your private key:

```powershell
ssh-add "C:\path\to\your_private_key"
```

If your key has a passphrase, enter it when prompted. You won't be asked for it again on subsequent logins—even after restarting your PC.

---

## Step 4: Verify the Key Is Loaded

List the fingerprints and paths of all keys currently stored in `ssh-agent`:

```powershell
ssh-add -l
```

Expected output looks similar to:

```text
2048 SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx C:\path\to\your_private_key (RSA)
```

*(Tip: use an uppercase `-L`—`ssh-add -L`—to print the full public key text instead of just the fingerprint.)*

---

## Step 5: Connect Without `-i`

You can now connect directly without specifying the key path:

```powershell
ssh user@your-server
```

---

## Managing and Removing Keys

To remove a specific key from `ssh-agent` (this does **not** delete the file on disk):

```powershell
ssh-add -d "C:\path\to\your_private_key"
```

To clear **all** keys stored in `ssh-agent` (useful if the original file was moved or deleted):

```powershell
ssh-add -D
```

---

## Gotcha: Testing Key-Only SSH on a Server

Because Windows `ssh-agent` persists keys in the background and automatically offers them to every server you connect to (and some GUI clients like MobaXterm can use it too), testing a server with plain `ssh user@your-server` can make it look like password login is still enabled when it actually isn't.

To verify your server genuinely blocks passwords without removing your key from the agent, force SSH to ignore both the agent and any default key files:

```powershell
ssh -o IdentityAgent=none -o IdentitiesOnly=yes user@your-server
```

Or explicitly request password-only authentication:

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password user@your-server
```

A properly locked-down server will immediately respond with:

```text
user@your-server: Permission denied (publickey).
```

---

## Quick Troubleshooting

| Error | Fix |
| :--- | :--- |
| `Error connecting to agent: No such file or directory` | Make sure `ssh-agent` is started (`Start-Service ssh-agent` in an elevated PowerShell). |
| `Permissions for '...' are too open` | Restrict file permissions to your user as shown in Step 2. |
| `Get-Service: Cannot find any service with service name 'ssh-agent'` | Install **OpenSSH Client** under Windows Optional features. |
| `ssh-add` hangs or ignores changes when using a different `ssh.exe` (e.g., Git Bash) | Git Bash ships its own `ssh` and `ssh-agent`. Run `C:\Windows\System32\OpenSSH\ssh-add.exe` or use Windows Command Prompt/PowerShell to target the Windows service. |
