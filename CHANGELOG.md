# Changelog

All notable changes to **WALTRONE Mouse Keeper** will be documented in this file.

This project is part of the **WALTRONE Community Tools** collection.

**Powerful · Simple · Secure · Independent · Connected**

---

## [1.2.2.0] - 2026-12-05

### Added

- Modern WALTRONE application design and updated product icon
- Light and dark appearance
- Multicolor mode and customizable color themes
- German and English user interface
- Session timer and improved activity controls
- Native Windows system tray integration
- Integrated software update interface for Microsoft Store installations
- Classic Windows installer for GitHub and WinGet distribution
- Automated dependency vulnerability auditing using pip-audit and OSV
- Automated third-party license inventory
- SHA-256 integrity verification
- Automated build and release security gates
- Automated WinGet manifest generation
- Installation and uninstallation verification script

### Changed

- Modernized application interface and settings window
- Improved mouse movement and optional auto-click controls
- Improved configuration handling and window position management
- Updated Python dependencies, including Pillow 13.0.0
- Replaced pystray with native Windows system tray integration
- Updated official website links to waltrone.de
- Unified Microsoft Store and classic Windows build workflow
- Extended third-party license documentation
- Updated GitHub documentation and application screenshots

### Fixed

- Legacy installation files remaining after upgrades
- Obsolete desktop and Start menu shortcuts
- Cleanup of outdated installation directories
- Preservation of personal settings during installation and uninstallation
- Various configuration, migration and application reliability issues

### Security and quality

- Automated Python dependency vulnerability audit completed without findings at the build audit timestamp
- 69 automated unit tests passed
- Native Windows system tray functionality tested
- Legacy installation migration tested
- WinGet package identification verified
- Classic installation and uninstallation tested
- Removal of program files and shortcuts verified in known classic installation locations
- Existing application and package identities preserved

### Distribution

- Microsoft Store (MSIX)
- GitHub Releases (classic Windows installer)
- WinGet Community Repository (package ID: WALTRONE.MouseKeeper, updated version subject to approval)

### Known limitations

- The classic Windows installer is currently not digitally signed. Windows SmartScreen may display a warning.
- Integrated software update functionality currently supports Microsoft Store installations only.
- Classic installations use WinGet for package updates once the corresponding version is available in the repository.
- Automated dependency auditing does not cover every native runtime component or unknown vulnerability.
- The bundled OpenSSL 3.5.9 runtime has known low-severity security findings. A runtime update is planned for a future release.

---

## [1.0.0.0] - 2026-05-06

### Added

- Initial public release of waltrone1 Mouse-Keeper
- Portable Windows utility for keeping a PC active during long-running tasks
- Small desktop interface for quick start and pause workflow
- Configurable activity interval
- Configurable mouse movement distance
- Optional auto-click function
- Auto-click disabled by default
- Always-on-top option
- Transparency setting
- Multiple color themes
- Settings window
- WALTRONE mascot / bunny branding
- Application icon
- Website link
- YouTube link
- Support link
- Local configuration handling
- Useful for uploads, exports, render jobs, presentations, monitoring workflows and similar long-running tasks
- py2exe build files for creating a Windows executable
- GitHub repository structure with README, LICENSE, CHANGELOG, screenshots and documentation folders

### Notes

- waltrone1 Mouse-Keeper is a small helper tool for local Windows use.
- The tool is intended to reduce interruptions caused by standby, idle state or screensaver behavior.
- The optional auto-click function should only be enabled when it is really needed.
- Auto-click should only be used in situations where automated clicking is appropriate and allowed.
- Some company or managed IT environments may restrict tools that simulate activity.
- Use responsibly and only on systems where you are allowed to run such tools.

---

## Versioning

This project uses a four-part version format:

`MAJOR.MINOR.PATCH.BUILD`

- **MAJOR:** Major product changes
- **MINOR:** New features and significant improvements
- **PATCH:** Bug fixes, security updates and quality improvements
- **BUILD:** Build and packaging revisions

---

## Official resources

- Website: https://waltrone.de/
- Microsoft Store: https://apps.microsoft.com/detail/9NZJQSZQBDKH
- GitHub Releases: https://github.com/waltrone1/waltrone1-mouse-keeper/releases
- Support: https://github.com/waltrone1/waltrone1-mouse-keeper/issues

---

**WALTRONE**

Software. Mit Charakter.

**Powerful. Simple. Secure. Independent. Connected.**
