# Better Car Mirrors 0.2 - Standalone

Manual adjustment of the game's existing vehicle mirrors, with a black/blue
pixel interface, controller support and automatic vehicle-model profiles.
Made by FBX. No VISE runtime or companion app is required.

## Requirements

Windows x64, Microsoft Visual C++ x64 runtime, game build 1.0.2.1 and a launcher
supporting native DLL mods in its mods folder. The tested setup uses Vodka
Continued 1.1.1. Other launchers, game builds and every vehicle model have not
all been verified.

## Installation and updates

1. Close the game and launcher. Extract the runtime ZIP.
2. Copy BetterCarMirrors.dll into the mods folder of YOUR launcher installation.
3. Disable older copies of BetterCarMirrors.asi, MirrorTools.asi, MirrorTools.dll or this DLL in other mods/plugins locations. Load one mirror plugin only.
4. Keep your existing MirrorTools.ini. No configuration file is bundled or needs to be overwritten.
5. Start the game, enter a vehicle and open the menu.

Only BetterCarMirrors.dll is needed to run the mod. The separate source ZIP
contains src, sdk and third_party for building and licence compliance; those
folders are not needed in the game installation. Existing VISE or Protocol:
Burnout installations may stay installed; VISE is not a dependency.

## Controls

RB/R1 + D-pad Up or Ctrl+F11 opens/closes the main menu.
Use D-pad/keyboard Up and Down to select an action, and A/Enter to activate it.
B/Esc closes the main menu.

Main menu:

- Configure mirrors
- Reset this vehicle
- Enable adjustment

Enable adjustment is at the bottom and defaults to ON for new profiles. Existing
saved ON/OFF choices are retained. X no longer toggles adjustment.

Select Configure mirrors to adjust the selected mirror:

| Action | Controller | Keyboard |
| --- | --- | --- |
| Select mirror | LB/RB | Tab |
| Vertical angle | D-pad Up/Down | Up/Down |
| Horizontal angle | D-pad Left/Right | Left/Right |
| Rotation (roll) | X/Y | Q/E |
| Return to main menu | B | Esc |

Angles change in 0.5-degree steps, with hold-to-repeat, within -30 to +30 degrees.
Roll helps straighten a mirror that is correctly aimed but tilted. Game actions
are suppressed while the menu is active. The main menu keeps ordinary D-pad
navigation; adjustment is active inside Configure mirrors.

## Automatic model profiles

Changes to all three mirrors and the enabled state save automatically after a
brief pause in editing, and flush on vehicle/menu exit. Profiles use a stable
64-bit model identifier and load when entering another vehicle of that model.
Failed writes are retained for retry. Older profiles without roll load with zero roll.

Fresh installations use mods/MirrorTools.ini. If that file is absent and an older
plugins/MirrorTools.ini exists, the older file is used. Keep the active INI when
updating or moving your profiles. Personal profiles are not included in this package.

Reset this vehicle restores zero offsets for ONLY the current vehicle model,
leaves adjustment enabled and saves automatically. Other model profiles are
untouched. Reset selected mirror and its old shortcut have been removed.

## Stability and limitations

Version 0.2 keeps mirror rotation applied through full/partial animation and
physical-part pose updates. Refreshes after manual edits restore the configured
angles afterwards. Normal pose-buffer changes during driving do not trigger
repeated full vehicle-animation refreshes. The user reported the final correction
working in game after the earlier position-reversion/flickering problem.

The mod adjusts the original mirrors; it does not add a separate reflection
camera. Side adjustment can rotate the housing as well as the reflection. Some
models may have unsupported or unusual mirror geometry. Original reflection
quality, distortion, FOV/zoom and draw distance are not changed. The mod does not
alter launcher graphics settings. Compatibility with every vehicle is not confirmed.

## Uninstall and support

Close the game and remove BetterCarMirrors.dll from mods. Keep MirrorTools.ini
to retain model profiles. To roll back, replace the DLL with your own previous
backup while the game is closed.

For a problem report, include the vehicle model, game/launcher versions and
BetterCarMirrors.log from the launcher folder. Describe whether the displayed
angles change or only the visible mirror moves.

## Build and licence

Run Build.cmd in an x64 Visual Studio Native Tools Command Prompt, with MSVC
C++20, MASM and a Windows SDK installed. Output: BetterCarMirrors.dll.
GPL-3.0-or-later. The VISE C ABI header and MinHook retain their MIT licences;
no VISE DLL is linked or loaded. Standalone support is adapted from Protocol
Burnout/Camera Tools. Entity traversal is based on Protocol Burnout/GTA6-Wheel by
kipavy, modified by FBX. See LICENSE, LICENSE-VISE and LICENSE-MinHook.txt in the
runtime package, or third_party/minhook/LICENSE.txt in the source package.
