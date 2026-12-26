# sbx

Bubblewrap sandbox so supply chain attacks don't expose my Windows install.

What it does:
- shares `/w` and a separate sandbox home (`~/.sbx-home`) between everything run through `sbx`
- hides your real Linux home, the Windows drives and Windows interop
- blocks privilege elevation (`sudo`, `su`) inside the sandbox
- allows starting sandboxed GUI apps from Windows

## Setup

### 1. Install WSL

In PowerShell **as Administrator**:

```powershell
wsl --install -d Ubuntu
```

Reboot if asked, then open Ubuntu and create your user. Choose a real password for `sudo`.

### 2. Install the requirements

Inside Ubuntu:

```bash
sudo apt update && sudo apt upgrade
sudo apt install bubblewrap
```

### 3. Install sbx

Copy `sbx` into your WSL home. In Windows Explorer, that is `\\wsl.localhost\Ubuntu\home\YOU`. Then:

```bash
cd ~                                   # folder where sbx is
sed -i 's/\r$//' sbx                   # fix Windows line endings, if any
sudo install -m755 sbx /usr/local/bin/sbx
sudo install -d -o "$USER" /w
```

### 4. Lock down WSL

Edit the config with `sudo vim /etc/wsl.conf`. Keep what is already there and add:

```ini
[automount]
enabled=false
mountFsTab=false

[interop]
enabled=false
appendWindowsPath=false
```

Then, from PowerShell:

```powershell
wsl --shutdown
```

After this, `C:` is no longer mounted and WSL can't launch `.exe` files (including `code .`).

### 5. Check

```bash
sbx check
```

Every line should say `ok`.

## Usage

```bash
sbx shell              # sandboxed shell
sbx run CMD            # run one command
sbx bg CMD             # run in background, log in /tmp/sbx-*.log
sbx -n shell           # no network
sbx -G shell           # no GUI or audio
sbx -g shell           # allow GPU
```

- Install untrusted tools (npm, pip in a venv, AI tools) from inside `sbx shell`.
- AI tool logins made inside the sandbox stay in `~/.sbx-home`.
- `sudo apt install` must run outside the sandbox. Package install scripts then run as root, so only use sources you trust.

## Windows Terminal profile

First, inside Ubuntu (outside `sbx`), make Ctrl+C and job control work in the sandbox shell:

```bash
echo 'dev.tty.legacy_tiocsti=0' | sudo tee /etc/sysctl.d/60-tiocsti.conf
sudo sysctl --system
```

Then, in PowerShell:

```powershell
$dir = "$env:LOCALAPPDATA\Microsoft\Windows Terminal\Fragments\sbx"
New-Item -ItemType Directory -Force $dir | Out-Null
@'
{
  "profiles": [
    {
      "name": "sbx",
      "commandline": "wsl.exe -d Ubuntu --cd /w -e /usr/local/bin/sbx shell"
    }
  ]
}
'@ | Set-Content -Encoding utf8 "$dir\sbx.json"
```

Close all Terminal windows and reopen. The plain `Ubuntu` profile is **not** sandboxed, so consider making `sbx` the default in Settings.

## GUI apps from Windows

Test with a small app:

```bash
sudo apt install x11-apps
sbx run xeyes
```

Create a desktop shortcut in PowerShell (interactive):

```powershell
$label = Read-Host "Label"
$command = Read-Host "Command"

wsl.exe bash -c 'command -v -- "$1" >/dev/null 2>&1' _ $command

if ($LASTEXITCODE -ne 0) {
  Write-Host "'$label': '$command' not avaliable."
} else {
  $s = (New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\$label.lnk")
  $s.TargetPath = (Get-Command wslg.exe).Source
  $s.Arguments = "-d Ubuntu --cd /w -- /usr/local/bin/sbx run $command"
  $s.Save()  
}
```

The Start menu entries that WSL creates by itself **do not use the sandbox**.

## Moving files

From Explorer:
- `\\wsl.localhost\Ubuntu\w`
- `\\wsl.localhost\Ubuntu\home\YOU\.sbx-home`

Treat anything in these folders as untrusted.

## Pushing from Windows

Don't run `git push` on the repo inside WSL: the sandbox can edit its hooks and config, which could then run on Windows. Keep a separate clone on Windows and fetch into it:

```powershell
git fetch //wsl.localhost/Ubuntu/w/project main
git log -p HEAD..FETCH_HEAD     # review
git merge --ff-only FETCH_HEAD
git push
```

Git may first ask you to mark the WSL path as a `safe.directory`.

## Limits

- Network is on by default, so sandboxed code can reach the internet, your LAN and possibly services on Windows.
- GUI apps can spy on other Linux GUI windows and use the Windows clipboard.
- Don't run or build things from `/w` or `~/.sbx-home` outside the sandbox.
- Kernel or WSL bugs can break out. For real malware, use a separate VM.
