# 🚀 XXMI Launcher: Custom Launch Examples

The **XXMI Launcher** supports a wide range of customization options for controlling how games are launched. It's nearly as flexible as the Windows command line. Below is a compiled list of common usage examples.

---

## 🔄 Load Model Importer and Wait

To make the launcher load a **Model Importer** and wait until the game is started manually or by another tool:

- Select **Manual** in **XXMI Launcher → Settings → General → Launch Settings → Game Launch** option menu.

Alternatively:

- Select **Custom** in **XXMI Launcher → Settings → General → Launch Settings → Game Launch** option menu.

- Set **Launch Command** to:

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

- Select **Custom** in **XXMI Launcher → Settings → General → Launch Settings → Game Launch** option menu.

- Set **Launch Command** to:

```cmd
"C:\Path\To\Tool\tool.exe" -arg1 -arg2
```

- Same, but with custom [working directory](https://en.wikipedia.org/wiki/Working_directory):

```cmd
start "" /D "C:\Path\To\Work\Dir" "C:\Path\To\Tool\tool.exe" -arg1 -arg2
```

> ⚠️ **Wuthering Waves** must be started in DirectX 11 mode with `-dx11` arg, else **WWMI** will **crash**.

---

## 🎮 Native Steam Launch

**XXMI Launcher** features fully automated integration with **Steam**.

To start the game **through Steam** (enables time tracking and access to the Steam overlay/shop):

1. Select **Steam** in **XXMI Launcher → Settings → General → Launch Settings → Game Launch** option menu.
2. Close the settings window.
3. Press **▶ Start** button in **XXMI Launcher**.

By default, game's **Launch Options** on **Steam** will be configured automatically (if Steam is running, it'll be restarted).

> To stop **XXMI Launcher** from managing **Steam**, disable **Configure Launch Options on Steam** option. See the option's tooltip to get an idea what to configure manually.

> To avoid skipping official launcher, disable **Skip Kuro Games Launcher** (or HoYoPlay) option (in this case make sure to enable **DirectX 11** mode in official launcher).

---

## 🎮 Direct Steam Launch

To launch a game with **Model Importer** directly from **Steam** using the **▶ Play** button, follow these steps:

### 1. Configure Steam Launch Options

Open **Steam Library**, right-click the game, select **Properties**, and navigate to the **General** tab to find **Launch Options**.

Add the following command:

```cmd
"C:\Path\To\XXMI Launcher\Resources\Bin\XXMI Launcher.exe" && %command% --nogui --xxmi WWMI
```

> ⚠️ Replace `C:\Path\To\XXMI Launcher` with the actual installation path of **XXMI Launcher**.

> ⚠️ Replace `--xxmi WWMI` with the appropriate argument for your game:
> - **Arknights: Endfield**: `--xxmi EFMI`
> - **Honkai Impact 3rd**: `--xxmi HIMI`
> - **Wuthering Waves**: `--xxmi WWMI`
> - **Zenless Zone Zero**: `--xxmi ZZMI`

### 2. Configure XXMI Launcher

Open **XXMI Launcher Settings** and navigate to **General → Launch Settings → Game Launch**.

Select **Direct** from the option menu.

Now pressing **▶ Play** button in **Steam** will start short-lived background **XXMI Launcher** process, which, in turn, will start the game process and inject the **XXMI DLL** into it.
