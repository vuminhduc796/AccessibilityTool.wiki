# Requirements
1. Android Studio

# Create Android emulators

# Manual set up for Android Studio

1. In Android Emulator tab, add the following devices:
<img width="745" alt="Emulator List" src="https://user-images.githubusercontent.com/68264720/220521664-00d3cef5-c689-4463-9eac-c6d2e4532c32.png">
    - Device names must be as shown in the photo.
    - Current phone device: Pixel 4 XL, tablet: Pixel C.
    - Please choose the device that ************************must not************************ have PlayStore support.
    - Choose API28.
    - For horizontal devices - choose startup orientation as landscape.
    <img width="521" alt="Landscape device" src="https://user-images.githubusercontent.com/68264720/220523344-97dbc206-e303-499b-ad37-f169f9bea183.png">

2. Install Accessibility Scanner

    - Install Accessibility Scanner mod in root folder ([scanner.apk](https://github.com/vuminhduc796/AccessibilityTool/blob/master/scanner.apk)).
    - Configure the Accessibility Scanner in  Settings > Accessibility.
    - Set permission display dialogue to not appear again.
<img width="477" alt="Screen Shot 2022-10-25 at 1 13 19 pm" src="https://user-images.githubusercontent.com/68264720/220523427-30bbecc5-0c5a-41e0-8785-99774ecfe3b9.png">

    - Move the Scan button to at the top left corner.
<img width="376" alt="Screen Shot 2023-02-22 at 11 41 29 am" src="https://user-images.githubusercontent.com/68264720/220523773-4d520920-d90a-4b69-a0d1-1530d90beff8.png">

    - Repeat the steps for all 4 emulators.


# Automatic snapshot installation (BETA)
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
