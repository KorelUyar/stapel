# macOS app icon (light and dark look)

- `AppIcon.icon`: Icon Composer file, light and dark look (one full-bleed picture per look on the app colour).
- `Assets.car`: `AppIcon.icon` compiled; the build copies it into `Contents/Resources` and sets
  `CFBundleIconName = AppIcon`. macOS 26 shows the dark look in dark mode; older macOS uses the flat
  pictures inside. The `.icns` next to it stays the light icon (`CFBundleIconFile`).

The pictures come from the uyarid.com characters (Design-Lead's app-icon set, 2026-12-12). After changing
`AppIcon.icon`, recompile with Xcode installed:

```sh
xcrun actool build/macos/AppIcon.icon --compile /tmp/appicon --platform macosx \
  --minimum-deployment-target 11.0 --app-icon AppIcon --output-partial-info-plist /tmp/appicon/p.plist
cp /tmp/appicon/Assets.car build/macos/
```
