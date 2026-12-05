# WALTRONE Mouse Keeper – Usage Guide

**Software. With character.**

Powerful · Simple · Secure · Independent · Connected

This document explains how to install, configure, use, update and uninstall **WALTRONE Mouse Keeper**.

Documentation version: **1.2.2.0**

---

## 1. About

WALTRONE Mouse Keeper is a lightweight Windows utility designed to help reduce idle-related interruptions during long-running tasks.

The application operates locally and provides configurable mouse movements, an optional automatic left-click function, a timer, customizable appearance and native Windows system tray integration.

Use the application responsibly and only on authorized systems.

---

## 2. Installation

### Microsoft Store

Download and install WALTRONE Mouse Keeper directly from the Microsoft Store:

[Microsoft Store](https://apps.microsoft.com/detail/9NZJQSZQBDKH)

This installation method supports native Microsoft Store updates.

### Classic Windows installer

Download the latest Windows setup executable from GitHub:

[Latest GitHub Release](https://github.com/waltrone1/waltrone1-mouse-keeper/releases/latest)

Run the installer and follow the installation instructions.

The classic installer is currently not digitally signed. Windows SmartScreen may display a warning. Always verify the download source before installing.

### WinGet

Once the corresponding package version is approved and available in the WinGet Community Repository:

```powershell
winget install --id WALTRONE.MouseKeeper --exact --source winget
```

Choose one installation channel to avoid unnecessary duplicate installations.

---

## 3. Getting started

1. Start WALTRONE Mouse Keeper.
2. Open Settings using the gear icon.
3. Configure the mouse pulse interval.
4. Configure the mouse movement distance.
5. Review the optional auto-click setting.
6. Close Settings.
7. Select Start.
8. Select Stop when the application is no longer needed.

Settings are automatically saved.

Settings cannot be changed while an activity session is running.

![Main interface](../screenshots/01_Multicolor.png)

---

## 4. Activity interval

The activity interval determines how often Mouse Keeper performs a mouse pulse.

| Setting | Value |
|---|---|
| Default | 20 seconds |
| Minimum | 5 seconds |
| Maximum | 3600 seconds |

Choose a reasonable interval for your authorized workflow.

The main interface displays the configured interval, the countdown until the next pulse and the elapsed session time.

---

## 5. Mouse movement distance

The movement distance determines how far the mouse pointer is moved during a mouse pulse.

| Setting | Value |
|---|---|
| Default | 1 pixel |
| Minimum | 1 pixel |
| Maximum | 10 pixels |

A small movement is sufficient for many workflows.

Mouse Keeper attempts to restore the previous pointer position only if the pointer has not been moved in the meantime.

---

## 6. Optional automatic left-click

Mouse Keeper provides an optional automatic left-click function.

- Disabled by default.
- Requires explicit confirmation when enabled.
- Displays a warning while enabled.
- Can interact with buttons and applications beneath the mouse pointer.

Only enable this function when necessary and appropriate.

Automatic clicks may trigger unintended actions. Do not use this feature in environments where automated input is prohibited or could cause damage.

---

## 7. Appearance and personalization

Mouse Keeper provides several options for personalizing the application:

- Dark and light appearance.
- Red accent color.
- Blue accent color.
- Android Green accent color.
- Purple accent color.
- Golden Yellow accent color.
- Multicolor timer ring.
- Active session glow effects.
- Automatic glow color changes.

Appearance settings do not change the core activity functionality.

| Red | Blue | Android Green |
| :---: | :---: | :---: |
| ![Red](../screenshots/03_Red.png) | ![Blue](../screenshots/04_Blue.png) | ![Android Green](../screenshots/05_Android_Green.png) |

---

## 8. Settings

Open Settings using the gear icon in the main window.

Available options include:

- Appearance and accent color.
- Mouse pulse interval.
- Mouse movement distance.
- Optional automatic left-click.
- Always on top.
- Glow during active sessions.
- Glow color cycling.
- Multicolor timer ring.
- Minimize to system tray.

Valid changes are saved automatically.

The Reset function restores factory settings after confirmation while preserving the selected language.

![Settings](../screenshots/02_Settings.png)

---

## 9. Windows system tray

When the system tray option is enabled, Mouse Keeper can continue operating while its main window is hidden.

The native Windows system tray integration provides:

- Restore the main window by clicking the tray icon.
- Open the context menu with a right-click.
- Open the application.
- Stop the current session.
- Exit the application completely.

Minimizing the application does not automatically stop an active session.

Always stop the session or exit the application when it is no longer required.

---

## 10. Language

Mouse Keeper supports:

- English (EN)
- German (DE)

The language can be changed directly from the main interface.

The selected language is saved automatically.

---

## 11. Software updates

### Microsoft Store installations

Open the Software update interface from Settings.

Available functions include:

- Check for updates.
- Install available updates.
- Enable or disable automatic update checks.
- Open Microsoft Store.

Automatic update checks are designed to remain unobtrusive.

Installation through the integrated update interface requires user confirmation. Windows may independently install updates according to its Microsoft Store settings.

### Classic Windows installations

The integrated Microsoft Store update function cannot update a classic EXE installation.

Classic installations can be updated by installing a newer official setup executable or through WinGet once the corresponding version is available:

```powershell
winget upgrade --id WALTRONE.MouseKeeper --exact --source winget
```

Stop any active session before updating.

Integrated WinGet update checking is not currently available within the application.

---

## 12. Uninstallation

### Microsoft Store

Open Windows Settings, navigate to Installed apps, select WALTRONE Mouse Keeper and choose Uninstall.

### Classic Windows installation

Use Windows Settings or WinGet:

```powershell
winget uninstall --id WALTRONE.MouseKeeper --exact
```

The classic installer is designed to remove application files and installation shortcuts while preserving personal settings.

Legacy application files and shortcuts from known previous installations are also addressed by the installation migration process.

Personal configuration files may remain in:

```text
%LOCALAPPDATA%\WALTRONE\Mouse-Keeper
```

These files allow settings to be retained during a future installation.

Do not delete shared WALTRONE directories, as they may contain data belonging to other applications.

---

## 13. Typical use cases

WALTRONE Mouse Keeper can be useful for authorized workflows such as:

- Long uploads.
- File exports.
- Rendering tasks.
- Presentations.
- Monitoring dashboards.
- Kiosk and display workflows.
- Controlled waiting periods.

The application is not intended to bypass organizational security requirements, access controls or workplace policies.

---

## 14. Security and quality

WALTRONE follows a security-conscious development and release process, including:

- Automated Python dependency vulnerability auditing.
- Third-party license documentation.
- Automated regression tests.
- SHA-256 integrity verification.
- Build and release security gates.
- Installation, upgrade and uninstallation checks.

These measures reduce risks but do not guarantee that the application or its dependencies are free from vulnerabilities.

For current release information and known limitations, please refer to the release notes and changelog.

[Changelog](../CHANGELOG.md)

[GitHub Releases](https://github.com/waltrone1/waltrone1-mouse-keeper/releases)

---

## 15. Troubleshooting

### The application does not start

- Verify that the installer was obtained from an official distribution channel.
- Check Windows security notifications.
- Check whether your system administrator restricts the application.
- Report persistent problems through the official support channel.

Do not disable security software or organizational security policies to run the application.

### The PC still goes to sleep

Check:

- Windows power settings.
- Display timeout.
- Sleep settings.
- Device management policies.
- Manufacturer-specific energy-saving settings.

Mouse Keeper may reduce idle-related interruptions but cannot guarantee that Windows remains active under all circumstances.

### Auto-click does not work as expected

- Verify that the function has been explicitly enabled.
- Check the current activity session.
- Make sure automatic clicking is appropriate and permitted.
- Stop the session immediately if unintended actions occur.

### The application is no longer visible

Check the Windows system tray.

If the system tray icon is present, click it to restore the main window or use its context menu.

### The Store update function is unavailable

Verify whether Mouse Keeper was installed through the Microsoft Store or through the classic Windows installer.

The integrated Store update function requires a Microsoft Store installation.

---

## 16. Responsible use

- Use Mouse Keeper only on authorized systems.
- Review your settings before starting a session.
- Stop the application when it is no longer needed.
- Be particularly careful with automatic left-clicks.
- Respect organizational policies and security requirements.
- Download updates from official distribution channels.

---

## 17. Support and license

- [Official WALTRONE website](https://waltrone.de/)
- [Microsoft Store](https://apps.microsoft.com/detail/9NZJQSZQBDKH)
- [GitHub Releases](https://github.com/waltrone1/waltrone1-mouse-keeper/releases)
- [Support and issue reporting](https://github.com/waltrone1/waltrone1-mouse-keeper/issues)
- [WALTRONE Community License](../LICENSE)

Third-party components remain subject to their respective licenses.

The software is provided under the terms of the applicable WALTRONE Community License and mandatory statutory provisions.

---

**WALTRONE**

Software. Mit Charakter.

**Powerful. Simple. Secure. Independent. Connected.**
