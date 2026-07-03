# G5 Media Converter — Downloads (v1.0.1)

Convert media for our shows — Video→MXF (Avid), image-sequence→MOV, proxies,
conform, contact sheets, and multi-step **Workflow** sessions. ffmpeg is built in.

## Download
- **Windows:** [G5-Media-Converter-Setup.exe](https://raw.githubusercontent.com/galleri5/g5-media-converter-releases/main/G5-Media-Converter-Setup.exe) — run it → install.
- **macOS:** [G5-Media-Converter.dmg](https://raw.githubusercontent.com/galleri5/g5-media-converter-releases/main/G5-Media-Converter.dmg) — open it → drag the app to Applications.

## ⚠️ First launch on macOS
The app isn't Apple-notarized yet, so on first open macOS says
*"Apple could not verify … is free of malware."* This is expected for an internal
app — it is safe. To open it (once per Mac):

1. Double-click the app → on the warning click **Done** (do **not** click *Move to Trash*).
2. Open  → **System Settings → Privacy & Security**.
3. Scroll down to *"G5 Media Converter" was blocked…* → click **Open Anyway** → confirm.
4. It opens normally from then on.

Terminal alternative: `xattr -dr com.apple.quarantine "/Applications/G5 Media Converter.app"`

## Updates
The app checks this page on launch and shows a **Download update** banner when a
newer version is available. (Published automatically by CI; `version.json` holds the current version.)
