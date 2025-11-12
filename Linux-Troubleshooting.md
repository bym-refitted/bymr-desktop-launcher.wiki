## Compatibility

Launcher version `0.3.5` and above uses the [experimental Tauri bundler](https://github.com/tauri-apps/tauri/pull/12491) and is compatible with most Linux distributions. It has been extensively tested on:

| Distribution | Status |
|-------------|---------|
| Ubuntu 25.04 | ✅ Primary testing platform |
| Linux Mint | ✔️ Community verified |
| Arch Linux | ✔️ Community verified |
| Fedora | ✔️ Community verified |
| SteamOS/Steam Deck | ✔️ Community verified |
| Other major distributions | ⚠️ Generally compatible |

<br>

## Troubleshooting

### 1) Invisible or Blank Window

**Symptom:** The launcher starts but displays only a blank/invisible window, or the window appears but shows no content.

**Cause:** This occurs when the launcher attempts to use hardware acceleration (GPU rendering) through WebKit's compositing mode. On some Linux configurations, particularly with certain GPU drivers or Wayland sessions, hardware acceleration may fail silently, resulting in nothing being rendered.

**Solution:** Force the launcher to use software rendering instead of hardware acceleration.

#### ⚡ Quick Fix

Run the launcher with the following environment variable:
```bash
WEBKIT_DISABLE_COMPOSITING_MODE=1 ./bymr-launcher_0.3.5_amd64.AppImage
```

#### 🔒 Permanent Fix (Desktop Shortcut)

To avoid typing this command every time, create a `.desktop` file:

1. Create a new file (e.g., `~/.local/share/applications/bymr-launcher.desktop`)
2. Add the following content:
```desktop
[Desktop Entry]
Name=BYMR Launcher
Comment=BYMR Launcher with software rendering
Exec=/bin/bash -c "WEBKIT_DISABLE_COMPOSITING_MODE=1 /path/to/bymr-launcher_0.3.5_amd64.AppImage"
Icon=application-x-executable
Terminal=false
Type=Application
Categories=Game;
```

3. Replace `/path/to/bymr-launcher_0.3.5_amd64.AppImage` with the actual path to your AppImage
4. (Optional) Replace the `Icon` value with a path to a custom icon file
5. Make the desktop file executable: `chmod +x ~/.local/share/applications/bymr-launcher.desktop`

The launcher should now appear in your application menu and will automatically use software rendering when launched.

#### Additional Notes

- Software rendering may have slightly lower performance than hardware acceleration, but is more stable across different system configurations
- If you continue experiencing issues, ensure the AppImage has executable permissions: `chmod +x bymr-launcher_0.3.5_amd64.AppImage`
---