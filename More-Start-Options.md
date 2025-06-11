# 🚀 XXMI Launcher: Custom Launch Examples

The **XXMI Launcher** supports a wide range of customization options for controlling how games are launched. It's nearly as flexible as the Windows command line. Below is a compiled list of common usage examples.

---

## 🔄 Load Model Importer and Wait

To make the launcher load a **Model Importer** and wait until the game is started manually or by another tool:

- Go to **Settings → Advanced → Custom Launch**
- Set the command to:

  ```cmd
  REM
  ```

> ✅ Yes, just `REM`. This acts as a no-op placeholder, effectively making the launcher wait until timeout.

---

## 🧩 Start Launcher from Another `.EXE`

To start the launcher without showing its GUI and immediately load a game with desired **Model Importer**, configure an external script or tool to replicate the behavior of a **Quick Launch Shortcut**.

- Configure the external runner to call:

```cmd
"C:\Games\XXMI Launcher\Resources\Bin\XXMI Launcher.exe" --nogui --xxmi WWMI
```

> 🔁 Replace `WWMI` with your game’s specific Model Importer (e.g. `GIMI`, `SRMI`, `WWMI`, `ZZMI`).

- Same, but with custom [working directory](https://en.wikipedia.org/wiki/Working_directory):

```cmd
start "" /D "C:\Path\To\Work\Dir" "C:\Games\XXMI Launcher\Resources\Bin\XXMI Launcher.exe" --nogui --xxmi WWMI
```

---

## 🛠️ Launch Game via External Tool

To configure the launcher to start an **external tool** (which in turn starts the game), set the command in:

- Go to **Settings → Advanced → Custom Launch**

- Set the command to:

```cmd
"C:\Path\To\Tool\tool.exe" -arg1 -arg2
```

- Same, but with custom [working directory](https://en.wikipedia.org/wiki/Working_directory):

```cmd
start "" /D "C:\Path\To\Work\Dir" "C:\Path\To\Tool\tool.exe" -arg1 -arg2
```

> ⚠️ **Wuthering Waves** must be started in DirectX 11 mode with `-DisableModule=streamline -dx11 -d3d11` args, else WWMI will crash.

---

## 🎮 Native Steam Launch

To start the game **through Steam** (to enable tracking, achievements, or access to the Steam overlay/shop), use:

- Go to **Settings → Advanced → Custom Launch**

- For **Wuthering Waves**, set the command to:

```cmd
"C:\Program Files (x86)\Steam\steam.exe" -applaunch 3513350 -DisableModule=streamline -dx11 -d3d11
```

> 🕐 **Note:** Launching via Steam introduces a ~10 second delay due to Steam's CLI startup time.

---

## 🎮 Direct Steam Launch

To start the game with **WWMI** via **[▶ Play]** button on Steam:

- Go to **Steam Library → Wuthering Waves → Right Click → Properties → General**

- Set the **Launch Options** to:

```cmd
"C:\Path\To\XXMI-Launcher\Resources\Bin\XXMI Launcher.exe" && %command%
```
- **[Optional]** If you want Steam to track the game, also add the following to **XXMI Launcher → Settings → Advanced → Custom Launch**

```cmd
"C:\Program Files (x86)\Steam\steam.exe" -applaunch 3513350 -DisableModule=streamline -dx11 -d3d11
```

> 🕐 **Note:** This optional step introduces a ~10 second delay due to Steam's CLI startup time.

---

## 📎 Additional Notes

- Always ensure file paths and game-specific arguments match your local configuration.
