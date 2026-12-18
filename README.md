# KeymaHub Companion

KeymaHub sends the keyboard and mouse connected to your Android phone to a nearby PC over Bluetooth LE HID. KeymaHub Companion is an optional app for that PC. It adds what BLE HID alone cannot do: Unicode text input (Korean, emoji and more), clipboard sync in both directions, and connection status.

KeymaHub works without the companion. This repository only hosts release builds; the source code is not public.

## Download

Get the files from [Releases](https://github.com/dean-laboratory/keymahub-companion-releases/releases/latest).

### Windows

- `KeymaHub-Companion-Setup-<version>-x64.exe` - installer (ARM64 PCs: `-arm64.exe`). Installs for the current user, no administrator rights needed.
- `KeymaHub-Companion-<version>-portable-x64.zip` - runs without installing (ARM64 PCs: `-arm64.zip`).

These downloads are not code-signed, so Windows SmartScreen warns on first run. Choose "More info" and then "Run anyway". The Microsoft Store copy is signed by the Store.

### Linux (x86_64)

Ubuntu, Debian, Linux Mint, Pop!_OS:

```
sudo apt install ./KeymaHub-Companion-<version>-amd64.deb
```

On Ubuntu 24.04 and later you can also double-click the .deb file to install it from App Center.

Other distributions (test bundle, Flatpak required):

```
flatpak install --user KeymaHub-Companion-<version>-x86_64.flatpak
```

Bluetooth needs the BlueZ service running.

## Privacy

https://apps.dean-lab.com/keymahub/privacy/
