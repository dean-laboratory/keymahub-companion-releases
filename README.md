# KeymaHub Companion

KeymaHub sends the keyboard and mouse connected to your Android phone to a nearby PC over Bluetooth LE HID. KeymaHub Companion is an optional app for that PC. It adds what BLE HID alone cannot do: Unicode text input (Korean, emoji and more), clipboard sync in both directions, and connection status.

KeymaHub works without the companion. This repository hosts the Linux release builds; the source code is not public.

## Windows

Get KeymaHub Companion from the Microsoft Store:

https://apps.microsoft.com/detail/9P8HNQ37GVDC

## Linux (x86_64)

Download the files from [Releases](https://github.com/dean-laboratory/keymahub-companion-releases/releases/latest). This repository only has Linux builds.

Ubuntu, Debian, Linux Mint, Pop!_OS:

```
sudo apt install ./KeymaHub-Companion-<version>-amd64.deb
```

On Ubuntu 24.04 and later you can also double-click the .deb file to install it from App Center.

Other distributions: the AppImage runs without installing.

```
chmod +x KeymaHub-Companion-<version>-x86_64.AppImage
./KeymaHub-Companion-<version>-x86_64.AppImage
```

The .deb and AppImage need glibc 2.39 or later (Ubuntu 24.04, Fedora 40, Debian 13 or newer).

A test Flatpak bundle is also available (Flatpak required):

```
flatpak install --user KeymaHub-Companion-<version>-x86_64.flatpak
```

Bluetooth needs the BlueZ service running.

## Privacy

https://apps.dean-lab.com/keymahub/privacy/
