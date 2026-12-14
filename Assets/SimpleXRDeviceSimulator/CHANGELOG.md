# Changelog

## [3.1.1] - 2026-12-14

### Fixed
- Command on an object that switches itself off when clicked (for example one that starts a step and stops being clickable) no longer leaves the grip held. Before, the next thing the pointer reached was clicked with nothing pressed.

## [3.1.0] - 2026-11-11

### Added
- H switches the mouse between the right and left controller. On the left hand, 1 and 2 press X and Y, and the laser starts from the left. A Left Hand box on the prefab sets which hand it starts on.

## [3.0.1] - 2026-11-11

### Fixed
- A right click teleports anywhere on a Teleportation Area whose collider is on another object, as in Unity's VR template. Before, only teleport spots worked there.

## [3.0.0] - 2026-11-11

### Changed
- The package folder is now `Assets/SimpleXRDeviceSimulator`, so the install link ends in `?path=Assets/SimpleXRDeviceSimulator`.
- The namespace is now `SimpleXRDeviceSimulator` (was `XREditorControls`). Code that uses the package needs its `using` line changed.
- The sample is now called Test Scene, opened with Tools > Simple XR Device Simulator > Open Test Scene (was Basic Scene).

## [2.1.1] - 2026-11-03

### Changed
- A left click fires the trigger on a pointed-at item, as the headset does.
- One click presses UI once.
- A left click grabs when the rig grabs with the trigger, so menus move as they do in the headset.
- The panel warning skips panels with nothing to press, and the Show Scene Warnings checkbox hides the on-screen box.

## [2.1.0] - 2026-10-25

### Added
- A and B buttons: hold 1 and 2 to press the right controller's primary and secondary buttons.

## [2.0.0] - 2026-10-25

### Changed
- A left click does only what the trigger does, through the toolkit's own controller ray, so UI and grabs work on the laptop only when they work in the headset.

## [1.0.0] - 2026-10-24

### Added
- First release: look around, click, grab, rotate, scale, teleport and snap turn with a mouse and keyboard.
- Basic Scene sample.
