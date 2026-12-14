# The Godfather Recomp for Windows

An experimental recompilation of **The Godfather: The Game (USA) (Limited Edition)** for PS2, serial **SLUS-21406**. Build it from your own ISO. The runtime is based on [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp), whose MIT license is included in its directory.

## Build and play on Windows 11

1. Extract this repository to a short path such as `C:\RecompGodfather`.
2. Open `ps2-native-recomp\Start.cmd`, choose **Add a game**, and select the ISO listed above.
3. Select **Build** to install the build tools and compile the game locally. Afterward, select **Play**.
4. To use the project’s keyboard layout and experimental F10 shortcut, close the game and copy `profile\keys.ini` and `profile\switches.txt` to `ps2-native-recomp\games\<name>`. Back up any existing files before replacing them.

See the [alpha testing guide](TESTING.md) for what to test and how to report issues.

## Repository layout

- `ps2-native-recomp/` contains the runtime, recompiler, and build tools.
- `profile/` contains the keyboard configuration, experimental settings, and optional 60 FPS patch.

The executable is built locally from the player’s own disc image.
