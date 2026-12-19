# KeymaHub Companion

KeymaHub sends the keyboard and mouse connected to your Android phone to a nearby PC over Bluetooth LE HID. KeymaHub Companion is an optional app for that PC. It adds what BLE HID alone cannot do: Unicode text input (Korean, emoji and more), clipboard sync in both directions, and connection status.

KeymaHub works without the companion. This repository hosts the Linux release builds; the source code is not public.

## Windows

Get KeymaHub Companion from the Microsoft Store:

https://apps.microsoft.com/detail/9P8HNQ37GVDC

## Linux (x86_64)

### Ubuntu, Debian, Linux Mint, Pop!_OS

Install from the KeymaHub Companion APT repository. You add it once, and updates then arrive with your other system updates.

```
sudo curl -fsSLo /usr/share/keyrings/keymahub-companion-archive-keyring.gpg https://packages.dean-lab.com/keymahub-companion/keymahub-companion-archive-keyring.gpg
```

```
printf 'Types: deb\nURIs: https://packages.dean-lab.com/keymahub-companion\nSuites: stable\nComponents: main\nArchitectures: amd64\nSigned-By: /usr/share/keyrings/keymahub-companion-archive-keyring.gpg\n' | sudo tee /etc/apt/sources.list.d/keymahub-companion.sources > /dev/null
```

```
sudo apt update && sudo apt install keymahub-companion
```

The repository is signed with this key:

```
C6D6 F4C8 A37F D116 43B2  4C54 1773 32E9 266E FCEE
```

You can also download the .deb from [Releases](https://github.com/dean-laboratory/keymahub-companion-releases/releases/latest) and install it (`sudo apt install ./KeymaHub-Companion-<version>-amd64.deb`). Installing the .deb adds the same APT repository, so later updates come through apt.

To stop updates from this repository, add the line `Enabled: no` to `/etc/apt/sources.list.d/keymahub-companion.sources`. Removing the package removes this file.

Requires Ubuntu 24.04, Debian 13, Linux Mint 22, Pop!_OS 24.04 or newer.

### Other distributions

Download the AppImage from [Releases](https://github.com/dean-laboratory/keymahub-companion-releases/releases/latest). It runs without installing.

```
chmod +x KeymaHub-Companion-<version>-x86_64.AppImage
./KeymaHub-Companion-<version>-x86_64.AppImage
```

The AppImage needs glibc 2.39 or later (Fedora 40, Debian 13 or newer).

A test Flatpak bundle is also available (Flatpak required):

```
flatpak install --user KeymaHub-Companion-<version>-x86_64.flatpak
```

Bluetooth needs the BlueZ service running.

## Privacy

https://apps.dean-lab.com/keymahub/privacy/
