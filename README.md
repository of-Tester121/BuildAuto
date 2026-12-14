# Build Auto

A small Windows desktop utility that automatically sends your **Place Building** input when you press one of your configured building-piece keys.

Build Auto has a compact, dark interface with editable keyboard and mouse bindings, Start/Stop controls, saved settings, and an optional Windows startup setting.

## Features

- Configure separate bindings for **Floor**, **Wall**, **Stairs**, and **Cone**.
- Configure a separate **Place Building** binding.
- Bindings can use keyboard keys or mouse buttons.
- Supported mouse buttons: left, right, middle, and the two side buttons (Mouse 4 and Mouse 5).
- Click **Change** next to a binding, then press the key or mouse button you want to assign.
- Use **Start** to enable the helper and **Stop** to disable it.
- Settings are saved automatically and can also be saved from the Settings tab.
- Optional setting to open Build Auto when Windows starts.
- Custom application icon is embedded in the Python source.

## How it works

When Build Auto is running and enabled, pressing any configured piece key (Floor, Wall, Stairs, or Cone) causes the app to send a short press of your configured **Place Building** input. The simulated input is released after approximately 8 milliseconds.

Build Auto listens for global keyboard and mouse input, so it can respond while another application is in focus. Input behavior can vary by game, Windows permissions, and the game's input or anti-cheat systems. Compatibility is not guaranteed in every game.

## Default keybinds

| Action | Default binding |
| --- | --- |
| Floor | `X` |
| Wall | `Q` |
| Stairs | `C` |
| Cone | `V` |
| Place Building | Left Mouse Button |

All bindings can be changed in the app.

## Download

Get the latest packaged Windows executable from the project's **[Latest Release](../../releases/latest)** page. Download `BuildAuto.exe` from the release assets and run it on Windows.

The executable is packaged with PyInstaller, so Python does not need to be installed to run the release build.

## Run from source

**Requirements:** Windows and Python 3.10 or newer.

1. Download or clone this repository.
2. Open Command Prompt in the project folder.
3. Install the dependency:

   ```powershell
   py -m pip install pynput
   ```

4. Run the app:

   ```powershell
   py BuildAuto.py
   ```

## Build the EXE yourself

Install the build dependencies:

```powershell
py -m pip install --upgrade pyinstaller pynput
```

Then, from the project folder, run:

```powershell
py -m PyInstaller --noconfirm --clean --onefile --windowed --name BuildAuto --icon BuildAuto.ico --collect-all pynput BuildAuto.py
```

The executable will be created at:

```text
dist/BuildAuto.exe
```

`BuildAuto.ico` is used as the Windows executable's file icon when building. The app's window icon is also embedded in the Python source, so the `.ico` file is not needed just to run `BuildAuto.py`.

## Settings location

Build Auto stores its configuration in:

```text
%APPDATA%\BuildAuto\settings.json
```

The settings file contains your selected bindings and Windows startup preference.

## Notes

- This version is for **Windows only**.
- Keep the app open while you use the helper.
- Use **Stop** or close the app to stop sending the Place Building input.
- If global input listening does not work, check Windows permissions and verify that `pynput` installed successfully.
- Use this tool in accordance with the rules of the game or application you are using it with.

## Source code

The Python source is included in this repository as `BuildAuto.py`.
