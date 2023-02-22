# Requirements
1. Android Studio

# Create Android emulators
## Using Android Studio
1. Open Android studio's virtual device manager.
2. Select create device
3. Select a device that does not have Play Store support
4. Select an API level 28 system image
5. Select either portrait or landscape orientation 
6. Select finish
7. Launch the emulator
8. Install scanner.apk by dragging it into the running emulator

## Using CLI

### Creating default emulators

```console
Usage: accessibility_tool.py emulator default [OPTIONS]

  Create default emulators.

Options:
  -t, --tablet  Create tablet emulators
  --help        Show this message and exit.
```
Example
`python accessibility_tool.py emulator default -t`

### Creating custom emulators

```console
Usage: accessibility_tool.py emulator create [OPTIONS]

  Create emulator

Options:
  -n, --name TEXT    Name of the emulator  [required]
  -d, --device TEXT  Device index or id  [default: pixel_xl]
  -h, --horizontal   Create the horizontal device
  -t, --tablet       Create tablet emulator
  --help             Show this message and exit.
```

Example
`python accessibility_tool.py emulator create -n <emulator_name>`

Creating emulators using CLI will also install scanner.apk automatically

# Set Up Accessibility Scanner
1. Launch the newly created emulator
2. Open Accessibility Scanner and follow on screen instructions
3. Ensure that "Don't show again" is ticked when screen capturing starts
4. Drag the blue bubble to the top left corner of the screen
5. Close the emulator
