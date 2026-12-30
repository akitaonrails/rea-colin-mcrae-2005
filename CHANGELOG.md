# Changelog


## Unreleased

## [0.6.7] - 2026-12-30

### Changed

- Updated bundled Xidi (`dinput8.dll` and `Xidi.32.dll`) from `v5.0.0` to
  `v5.0.1`, restoring `[Import]` config support and fixing legacy DirectInput
  buffered controller input data ([#8](https://github.com/akitaonrails/rea-colin-mcrae-2005/issues/8)).

## [0.6.6] - 2026-12-20

### Changed

- Updated `rea-launcher-sdk` to `v0.17.1`.

### Fixed

- Wheel layer (`rea_dinput.dll`): recognises Logitech's RS50 direct-drive
  wheel base (`046d:c276`) and keeps `lY`/`lRz` for accelerator and brake when
  rim dual-clutch paddles on `lRx`/`lRy` also rest at `+32767`
  (`rea-launcher-sdk` `v0.15.3`).
- Wheel layer (`rea_dinput.dll`): `SetCooperativeLevel` now returns `E_HANDLE`
  for null or invalid exclusive/foreground window handles, and zero-duration
  force-feedback effects are created on the physical wheel with `INFINITE`
  duration (`rea-launcher-sdk` `v0.17.1`).

## [0.6.5] - 2026-12-14

### Changed

- Updated `rea-launcher-sdk` to `v0.15.0`.
- Updated bundled Wine/Proton DXVK (`x32/d3d9.dll`) from `v3.2` to `v3.2.1`, a bugfix release (a Direct3D 9 regression fix among others) ([#7](https://github.com/akitaonrails/rea-colin-mcrae-2005/issues/7)).
- The weekly upstream watch matches any innoextract version (`innoextract-*-windows.zip`) instead of 1.9 only, so a new innoextract release is reported as an update rather than as a missing file.

### Fixed

- Windows 10/11: the private copy of the game's executable now lists
  `rea_dinput.dll` the way Windows' loader expects (the address slots are
  filled on disk, and an IAT directory is declared when the game has none),
  the SDK fix for the same defect that crashed OutRun 2006 at start with the
  wheel on; Wine was never affected (rea-launcher-sdk v0.14.2).

## [0.6.4] - 2026-12-06

### Changed

- Updated `rea-launcher-sdk` to `v0.13.0`. Its wheel layer (`rea_dinput.dll`)
  now finds pedals that read all zeros until they move (a Fanatec CSL DD
  standing still) and takes a pedal's rest only once it has held still for
  2 seconds; without a calibration of your own it uses the shared
  `wheel.ini` the rea arcade hubs and RAD Mobile's wheel wizard write, also
  under Wine on Linux (through the Linux helper)
  ([akitaonrails/rea-launcher-sdk#5](https://github.com/akitaonrails/rea-launcher-sdk/issues/5)).

## [0.6.3] - 2026-12-04

### Fixed

- **Gamepad right trigger (accelerate) on Steam Deck and XInput controllers**
  ([#5](https://github.com/akitaonrails/rea-colin-mcrae-2005/issues/5)): for a
  DirectInput gamepad (`type 1`), `cmr5.exe` routes both analogue accelerate
  and analogue brake through mapper slot 6 (`0x46e995`, `0x46e9bd`), overwriting
  slot 6's axis with brake's control and defaulting slot 6's minimum to `0`
  (`0x584ccb`), which ignored `RotX` and clamped negative trigger travel to
  zero. `Xidi.ini` now maps both triggers onto `RotY` (`TriggerRT = Axis(RotY,
  -)`, `TriggerLT = Axis(RotY, +)`), `controls::pad_record` binds both pedals to
  `RotY` with mapper slot 6's full bidirectional calibration seeded, and
  untouched `0.6.0`-`0.6.2` pad records upgrade automatically on launch.

### Changed

- Updated bundled Wine/Proton DXVK (`x32/d3d9.dll`) from `v3.1.1` to `v3.2` ([#6](https://github.com/akitaonrails/rea-colin-mcrae-2005/issues/6)).

## [0.6.2] - 2026-11-21

### Changed

- Replaced placeholder launcher icon with custom high-contrast 256×256 CMR 2005 rally artwork for Windows executable and Linux AppImage shortcuts.

All notable changes to the Colin McRae Rally 2005 launcher. Versions are git tags
(`vX.Y.Z`) matching the `cmr2005-launcher` crate version.

## [Unreleased]

## [0.6.1] - 2026-11-20

### Fixed

- **No more 3.4 GB data duplication under Wine / Steam Deck** (#3): updated
  `rea-launcher-sdk` to v0.12.3 so `data/` and `fonts/` fall back to file
  symbolic links when hard links cannot cross drives (such as Wine's `Z:`
  to `C:` on Linux / Steam Deck), instead of copying all 3.4 GB into the
  private runtime folder.
- **Steam Deck Game Mode aspect ratio** (#4): when running under Wine inside
  gamescope on a screen whose aspect ratio differs from the game's picture
  (such as Steam Deck Game Mode's 1280×800 screen with the 1280×720 16:9
  preset), the launcher now runs `cmr5.exe` in a matching Wine virtual
  desktop (`1280×720`) so gamescope letterboxes it cleanly instead of
  stretching vertically to 16:10.

## [0.6.0] - 2026-11-20

### Added

- **Gamepad vibration and trigger pedals** (#2). The launcher's copy of
  the game loads Xidi 5.0.0 (with the VC++ runtime DLLs it needs), which
  shows the game an Xbox-style pad the way it needs it: the left stick
  steers, RT and LT are the accelerator and the brake on axes of their own
  (both at once work), Start pauses, and the game's force feedback reaches
  both motors. A new **Controls** tab holds the **Gamepad** switch, also
  `controller` in `launcher.cfg` and `--controller on|off`; on by default.
  Under Wine and Proton the launcher sets `cmr5.exe`'s DLL overrides for
  Xidi itself.
- With an `OPTIONS` written, the launcher sets the pad up in the game's
  controls before a start: the triggers bound, vibration on at 80 %, and
  player 1 moved from the keyboard to the pad when one is plugged in
  (also on a later start, when the pad was off the first time). Your
  changes in the game are kept; a start with the wheel puts the wheel in
  the pad's place and back again.

### Changed

- **Gamepad off** gives exactly 0.5.0's behaviour: Xidi, its `Xidi.ini`
  and the launcher's Wine overrides for it are taken out again (a
  player's own stay), and the controller record the game had comes back.
  The `wheel-records` file now also keeps the pad's record (0.5.0's file
  still reads).

## [0.5.0] - 2026-11-13

### Added

- **Wheels.** The launcher's copy of the game loads the SDK's wheel layer
  (`rea_dinput.dll`), which shows the game one wheel, "rea wheel", made
  from your wheel and your pedals (also pedals on their own USB): the
  steering after a steering lock you choose (540° by default), throttle
  and brake on their own axes, the game's force feedback at your
  strength. A new **Wheel** tab in the settings window sets it up: wheel
  support (Auto, On, Off), which wheel and pedals, a live check of what
  the game gets, steering lock, deadzone and curve, pedal inversion and
  calibration, force-feedback strength, direction and a test. Every
  setting is also a `launcher.cfg` key and a flag (`--wheel`,
  `--wheel-lock`, `--wheel-ffb`, …); the pedal calibration is kept in
  `rea_wheel.ini` beside `launcher.cfg`.
- When the game will see the wheel, the launcher sets it up in the game's
  own controls (`saves\OPTIONS`): player 1 drives with "rea wheel",
  steering, accelerator and brake bound, force feedback on, autocentre
  off. Your later changes to those controls in the game are kept. A start
  without the wheel puts back the controller the game had (your pad, as
  you set it up), and a launcher that never shows the wheel never changes
  `OPTIONS`. The game writes `OPTIONS` when it first saves: until then
  there is nothing to set up, and the wheel is set up from the next start.
- **Not tried on a real wheel yet:** checked with the real game under Wine
  and a stand-in wheel (the game binds "rea wheel", keeps its controls,
  and gets its pad back without it). If your wheel misbehaves, set
  `wheel_log = on`, play once and [open an issue](https://github.com/akitaonrails/rea-colin-mcrae-2005/issues/new?template=bug-report.yml) with your wheel's
  model, `launcher.log` and `runtime\rea_wheel.log`.

### Changed

- Built on rea-launcher-sdk v0.9.0 (from v0.7.0).
- The package holds `components/rea_dinput.dll`, and the runtime's
  `cmr5.exe` imports it after `rea_close_hook.dll`. With wheel support
  Off, or Auto without a wheel, it gives the game its DirectInput
  untouched.

## [0.4.2] - 2026-11-10

### Fixed

- The unpack window (the first start from GOG's installer) credits the
  photo again, as the settings window does ("Photo: KevBow, CC BY 2.0
  (Wikimedia Commons)", small in the photo's lower left; screen readers
  read it too). The window lost it when it moved to the SDK's in 0.3.0.

### Changed

- Built on rea-launcher-sdk v0.7.0.

## [0.4.1] - 2026-11-10

### Fixed

- **No administrator rights needed for the game's settings, on any
  Windows.** The launcher used to write the game's registry key under
  `HKEY_LOCAL_MACHINE`; without administrator rights Windows put it in
  a per-user copy (the VirtualStore) that the game is not guaranteed to
  see, and then the game can't find its files and crashes at start while
  `--check` said ready (the same problem as Colin McRae Rally's issue
  #6). The game's settings now live in
  `HKEY_CURRENT_USER\Software\Codemasters\Colin McRae Rally 2005`, and
  `rea_close_hook.dll`, which the game already loads, shows them to the
  game where it looks for them. Your language, Graphics options and
  screen size are carried over from where the game kept them before.
  The launcher reads the values back after writing them: Play and
  `--check` stop with what is wrong instead of starting a game that
  can't run. `--check` also says where the settings are, and fails
  when `rea_close_hook.dll` is missing or the game's exe can't load it.
- Restoring the Graphics options after the game resets them (0.4.0)
  works on the new key.

## [0.4.0] - 2026-11-09

From a player's report on Quiver and issue #1.

### Added

- **Advanced particles** (Picture tab, `advanced_particles`,
  `--advanced-particles`), on by default: the launcher starts the game
  with its `FORCEHT` switch, so the game's own Advanced particles option
  (Options, Graphics) is available on AMD and on Intel processors newer
  than 2004. Without it the game greys the option out. Turn it off here or
  in the game; heavy snow on the Swedish stages can hide the road with it
  on.

### Fixed

- Graphics options lost after changing the resolution: when the game
  can't use the picture size it is given, or finds a graphics card other
  than last time (another GPU, a driver update, DXVK in or out), it drops
  to 640×480 and resets every Graphics option to its defaults. The
  launcher now notices this after the game exits, puts your graphics
  options and the last size back, and says which happened. When the size
  was the cause, it also shows a message asking for another Resolution
  or the Original look.
- `launcher.log` explains the game's very first start, which always runs
  at 640×480 (and the menus look squeezed in the Widescreen look); the
  size you chose applies from the second start.

## [0.3.0] - 2026-11-09

### Added

- Once the game is unpacked from GOG's installer, the **Game folder**
  setting points at the unpacked folder (`launcher.cfg`), so later starts
  find an installed game and the installer files are no longer needed;
  `launcher.log` says so. A folder given with `--game` is never saved
  over: the log names the unpacked folder instead. Players who unpacked
  with 0.2 get the same on their next start, without unpacking again.
- `--check` on the installer folder says what the first Play does, where
  the game is unpacked and how much free space it needs (or that it is
  unpacked already); it never unpacks.
- The settings window's note under the game folder says the same for the
  installer, and for the unpacked folder that the installer files are no
  longer needed.
- Any other Inno Setup installer in the game folder is left alone and
  reported with its SHA-256, like an unknown `setup_colin2005.exe`.

### Changed

- Updated rea-launcher-sdk to v0.5.0. The installer unpacking, its
  progress window and innoextract's packaging are now the SDK's (they
  were moved there from this launcher); the behaviour is the same. The
  unpack window's button is now **Stop unpacking** (also Escape and the
  pad's B), and the free-space check asks for the game plus a tenth
  (about 3.9 GB). The unpacked folder's marker is now `.rea-unpacked`;
  the 0.2 marker `.cmr2005-unpacked` is renamed on the next start.
- innoextract is checked at start like the other components when the game
  folder holds the installer.

## [0.2.3] - 2026-11-07

### Changed

- Updated rea-launcher-sdk to v0.4.4: the AppImage's portable Wine is
  now 11.21, which fixes the startup crash on machines that cannot
  reserve ~64 GiB of address space (16 GB handhelds).
- The Widescreen look now caps the game at 60 fps (VSync stays on), which
  keeps its frame-rate-timed animations steady; the Picture tab's
  Frame-rate cap raises it if wanted. As before, the cap works under Wine
  and Proton only.
- The README says where the game's own options live: advanced particles,
  post processing effects, texture and shadow settings, EAX 4.0, Vsync and
  refresh rate, and controller calibration and vibration. It also says
  how to cap animations at 60 fps on Windows, and that saves are per Windows
  user.

## [0.2.2] - 2026-11-05

To avoid antivirus false positives: a player's antivirus flagged another
rea launcher on Windows, so this launcher no longer looks like the
programs those checks are built to catch.

### Changed

- Updated rea-launcher-sdk to v0.4.3.
- `CMR2005Launcher.exe` now says what it is: its name, version, publisher
  and icon show in Explorer's Properties and in the task manager.
  Antivirus programs are less likely to flag a program that does.
- The launcher no longer reaches into the running game to make Alt+F4 and
  closing the window work. Instead, the game's private copy loads the
  launcher's `rea_close_hook.dll` itself when it starts. Your own game
  files are still never changed. Quitting works as before: closing the
  window or the game's own Exit end it, and Alt+F4 does while the mouse
  moves (the game keeps the keyboard to itself).

## [0.2.1] - 2026-11-03

From a native Windows 10 test of the launchers (rea-launcher-sdk#1).

### Changed

- Updated rea-launcher-sdk to v0.4.2.
- The README says what to do when Windows SmartScreen stops the first
  start ("Windows protected your PC": More info, then Run anyway), and
  lists every registry entry the launcher writes, with how to remove them
  when you uninstall.
- New releases of DXVK and innoextract are now watched every week, so
  the launcher hears of them.

### Fixed

- `--check` refusals and every error are now printed to standard output,
  like the other rea launchers. Before, they went to standard error only,
  so `CMR2005Launcher.exe --check > report.txt` gave an empty file.

## [0.2.0] - 2026-11-03

### Changed

- Updated rea-launcher-sdk to v0.4.1.
- Starting the launcher a second time while the game runs now says so
  and exits with code 5. Before, it quietly exited with 0. If the
  settings window is open, it comes to the front as before.
- The settings window is titled "Colin McRae Rally 2005 Launcher", so it
  can't be mistaken for the game's own window.

### Fixed

- Linux (`cmr2005-play`, the AppImage): if the launcher crashes or is
  closed by force while you play, the game keeps running, and the session
  ends when the game does. Before, the game was ended with it.
- If the launcher was closed by force while the game kept running, the
  next start no longer prepares the game's files under the running game.
  It says the game is still running instead.
- Alt+F4 in the game: the launcher now reads it from the keyboard, which
  the game keeps to itself. The game only notices it when something else
  happens at the same moment, such as the mouse moving, so with only the
  keyboard Alt+F4 still does nothing. Closing the window and the game's
  own Exit work as before.
- Under `cmr2005-play`, the AppImage and Proton, an error when Play
  starts the game (the game folder is gone, an unknown `cmr5.exe`) is now
  shown in a dialog. Before, it only went to `play.log` and the game
  simply never appeared. It is still printed for the log as well
  (rea-launcher-sdk's `report` rule).

## [0.1.0] - 2026-11-02

### Added

- Scaffold from rea-launcher-sdk v0.3.3 (`scripts/new-launcher`): edition
  table and unknown-edition refusal, option table (`look`, `resolution`,
  `vsync` as examples), settings window, `--check`, `--no-window`, the
  Linux helper, packaging and CI.
- Fixes the startup crash at `0x41DA27` (the "Wine dead-end"): every
  launch writes the game's `INSTALL_PATH` and `SAVEGAME_PATH` registry
  values (HKLM 32-bit view, or the per-user VirtualStore without admin
  rights), pointing at the private copy and the saves folder.
- Plays from GOG's installer files: the first start unpacks the game with
  the bundled innoextract 1.9, so the installer (which hangs under Wine) is
  never run. Unknown installers and missing or wrong-sized parts are
  refused with a reason.
- The GOG v1.1 `cmr5.exe` is a known edition.
- Looks: Original, Widescreen (the largest 16:9 size that fits the screen,
  with the game's `WIDESCREENDISPLAY` view) and Steam Deck (1280x720,
  60 fps). Options `resolution`, `fps_limit` and `vsync`.
- Under Wine and Proton: DXVK 3.1.1's `d3d9.dll` (a stage went from about
  20 fps to over 1000), `dxvk.conf` for the frame-rate cap and VSync, and
  `cmr5.exe`'s per-program DLL override.
- Saves live in their own folder; saves already in an installed game's
  `SG` folder are copied there once.
- Closing the game's window ends the game (the SDK's close hook,
  `PC_CMR5`): the window's close button, the compositor's close (Super+W,
  a desktop's Alt+F4 binding). The game itself ignores these.
- A screen mode the display does not list is replaced by the nearest
  listed 16:9 mode (the game quits at once otherwise).
- One launcher at a time.
- The first start from GOG's installer shows a window with the unpack's
  progress and the time left; Cancel stops it and removes the partial
  copy.
- Under Wine outside gamescope with a portrait main monitor, the game runs
  in a Wine virtual desktop sized to the landscape monitor (it stopped
  with "Adapter has no modes" otherwise).
- A new Wine prefix's first start no longer fails to open the settings
  window ("failed to find a matching configuration"): after switching Wine
  to GLX the launcher starts itself again, so the switch applies.
- The zip and the AppImage carry `components/` (DXVK's `d3d9.dll`,
  innoextract, the close hook), fetched by SHA-256 at package time; CI
  builds the close hook.
- The settings window takes the game's identity: the menus' white band,
  warm-black headings and sepia, the logo's red for Play, and a sepia
  photo of Colin McRae's Škoda Fabia WRC at Wales Rally GB 2005 (KevBow,
  CC BY 2.0). Sliders and number boxes are light with dark text.
- `linux/cmr2005-play`: gamescope takes the size the look gives (the
  screen for Widescreen and the first start, 1280x800 for Steam Deck,
  640x480 for Original); a `resolution` or flag wins.
