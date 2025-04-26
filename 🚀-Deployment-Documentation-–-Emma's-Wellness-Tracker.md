This guide explains how to run the CS690 Final Project – **MoodLogger** – as a self-contained application on Windows and macOS.

---

📥 Download the Latest Release

- [Get the latest version from GitHub Releases](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/releases)

---

## 💻 System Requirements

### Windows
- Windows 10 or 11 (64-bit)
- No .NET SDK required
- ~30 MB free space

### macOS
- macOS 11+ on Apple Silicon (M1, M2, M3)
- No .NET SDK required
- Terminal access for first-time run (Gatekeeper)

---

## 🧰 Installation Steps

# ✅ Windows Instructions
1. Download `windows.zip` from the [Releases](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/releases).
2. Right-click > Extract All to unzip the folder.
3. Open the extracted folder.
4. Double-click `MoodLogger.exe` to launch the app!

# 🍎 macOS Instructions
1. Download `mac.zip` from the [Releases](https://github.com/alina-phan/CS690-FinalProject-MoodLogger/releases).
2. Extract the archive (`Right-click > Open With > Archive Utility` or double-click).
3. Open Terminal, navigate to the extracted folder, and run:
   ```bash
   chmod +x MoodLogger
   ./MoodLogger
   ```
4. If Gatekeeper blocks it:
* Right-click the app → Open
* Click “Open Anyway”

# 🔍 What This App Tracks

1. Mood
2. Sleep
3. Food
4. Physical activity
5. Weather

All entries are saved locally to `logs.json`

# 🧪 Want to Build from Source?
```git clone https://github.com/alina-phan/CS690-FinalProject-MoodLogger.git
cd CS690-FinalProject-MoodLogger/MoodLoggerProject
dotnet run --project MoodLogger.csproj
```
Requires `.NET SDK 9.0` installed.