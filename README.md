# scoop-msoa

Scoop bucket for [MSoA](https://github.com/ciao22king/MSoA): run apps and installers built for a newer macOS or Windows on the system you already have.

## Install

```powershell
scoop bucket add msoa https://github.com/ciao22king/scoop-msoa
scoop install msoa
```

`msoa` then runs the Windows side of MSoA (the launcher in the release zip, `win/bin/msoa.exe`, which drives `msoa.ps1`).

## Upgrade / uninstall

```powershell
scoop update; scoop update msoa
scoop uninstall msoa
scoop bucket rm msoa
```

The macOS side of MSoA installs with Homebrew: `brew install ciao22king/msoa/msoa`.
