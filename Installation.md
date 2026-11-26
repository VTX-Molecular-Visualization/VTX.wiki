# Installation

## Download

Pre-built VTX packages are available from the [latest GitHub release](https://github.com/VTX-Molecular-Visualization/VTX/releases/latest).

Download the package that matches your platform:

- **Windows installer**: recommended for a regular Windows installation.
- **Windows portable package**: extract the archive and run `vtx.exe`.
- **Linux AppImage**: download the AppImage, make it executable, and run it:

```bash
chmod +x VTX*.AppImage
./VTX*.AppImage
```

## Application folders

### Installed packages

For installed packages, VTX stores application files and user data in separate folders.

On Windows, the installed binary is stored in `%LOCALAPPDATA%\VTX\`.
User data is stored in the system roaming application data location, inside a `VTX` folder.

Examples:

- Windows: `%APPDATA%\VTX\`
- Linux: `~/.local/share/VTX/`

This folder contains:

- `cache/`: downloaded molecular files.
- `colors/`: color layout presets.
- `config.ini`: application settings.
- `effects/`: graphics config presets.
- `hdris/`: HDRI environments.
- `logs/`: application logs.
- `materials/`: material presets.
- `representations/`: representation presets.

Snapshots are stored separately in the system pictures location, inside `VTX/snapshots/`.

Examples:

- Windows: `%USERPROFILE%\Pictures\VTX\snapshots\`
- Linux: `~/Pictures/VTX/snapshots/`

On Windows, uninstalling the installed package also removes the VTX user data folder.

### Windows portable package

The Windows portable package keeps user data next to the portable application root. This makes it possible to move the extracted folder to another location while keeping the configuration, logs, cache, presets, and snapshots with it.

## Logs

If you report a bug or a crash, include the latest log file from the `logs/` folder.
