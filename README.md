# wordcraft_v0.21.0-for-macos-catalina

An unofficial, native **macOS Catalina (`10.15+`)** compatible build of [WordCraft](https://github.com/storytold/wordcraft) `v0.21.0` for Intel (`x86_64`) Macs.

> **Disclaimer:** This is an independent community build compiled directly from the official open-source repository. All credit, trademarks, and copyright belong to the original WordCraft authors at [storytold/wordcraft](https://github.com/storytold/wordcraft).

---

## Compatibility

| System | Status | Notes |
| :--- | :--- | :--- |
| **macOS Catalina (10.15)** | Supported | Native `x86_64` build |
| **macOS Big Sur (11) – Sequoia (15)** | Supported | Native on Intel Macs; works on Apple Silicon via Rosetta 2 |
| **macOS Mojave (10.14) & older** | Not Supported | Minimum deployment target is `10.15` |

---

## Download & Installation

1. Go to the **Releases** section on the right side of this page and download `wordcraft-0.21.0-macos-x86_64.dmg`.
2. Double-click the `.dmg` file to open it.
3. Drag **WordCraft.app** into your **Applications** folder.

---

## Fixing the First-Launch Security Warning (Gatekeeper)

Because this community build is **ad-hoc signed** and not notarized with a paid Apple Developer certificate, macOS will block it on the first launch. You only need to bypass this once:

### Option 1: Without Terminal
1. Open your **Applications** folder.
2. **Right-Click** (or **Control + Click**) on **WordCraft.app** and select **Open**.
3. Click **Open** in the popup dialog.  
   *(If the Open button does not appear, go to **System Preferences**, open **Security & Privacy**, click the **General** tab, and select **Open Anyway**.)*

### Option 2: If macOS says "WordCraft is damaged and can't be opened"
Make sure **WordCraft.app** is inside `/Applications`, open **Terminal**, and run:

```bash
xattr -cr /Applications/WordCraft.app
```

After running this command once, WordCraft will open normally with a double-click.

---

## What Was Changed

No application source code was modified. Official WordCraft macOS builds set the minimum version to `11.0` (Big Sur), so only the deployment target was lowered to `10.15`:

- `packaging/macos/package.sh`: Set `MACOSX_DEPLOYMENT_TARGET=10.15`
- `packaging/macos/Info.plist.in`: Set `LSMinimumSystemVersion` to `10.15`
- Compiled natively on macOS Catalina (`x86_64`) using `rustc 1.100.1` via `./packaging/macos/package.sh --arch x86_64`

---

## Important Notes

- **Do not install official in-app updates** if prompted — official updates target macOS `11.0+` and will stop working on Catalina.
- **No warranty:** Provided as-is for users running macOS Catalina who want to use WordCraft without upgrading macOS.

---

## Credits & License

- Original project and source code: [storytold/wordcraft](https://github.com/storytold/wordcraft)
- Please refer to the original repository for full license terms and documentation.
