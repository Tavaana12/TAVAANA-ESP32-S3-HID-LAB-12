TAVAANA ESP32-S3 HID Lab
Educational USB HID experiments for an ESP32-S3 development board.
Purpose
This repository is for learning how USB Human Interface Device (HID) features work with ESP32-S3. Experiments should be performed only on devices and applications that you own or are explicitly authorized to test.
Safety scope
Use keyboard tests only in a blank text editor or notes application.
Use touchscreen tests only in a drawing canvas or touch-test application.
Do not run HID experiments on a phone lock screen, PIN prompt, password field, or other authentication screen.
This project does not attempt to guess credentials, unlock phones, or bypass Android security.
Hardware
ESP32-S3 development board with native USB support
USB data cable that supports data
A computer or Android device for compatible HID testing
Check the documentation for your exact ESP32-S3 board. USB connector functions and menu options differ between board models.
Arduino IDE setup
Install Arduino IDE.
Install esp32 by Espressif Systems from Boards Manager.
Connect the ESP32-S3 using the appropriate native USB connector.
Select the exact board model and correct port.
Configure USB mode according to the board and Arduino-ESP32 core version.
Planned examples
TAVAANA_HID_KEYBOARD_TEST.ino --- a one-shot, harmless text-entry demonstration for a focused text editor.
TAVAANA_HID_TOUCH_DRAW_TEST.ino --- a touchscreen drawing demonstration for a blank drawing canvas.
Compatibility notes
USB HID behavior depends on the ESP32-S3 board, Arduino-ESP32 core version, USB configuration, target operating system, and device firmware. Touchscreen digitizer support is not universal. Coordinates may require calibration for a particular display and orientation.
Troubleshooting
If the board is not detected, verify the USB cable supports data and that the correct connector is being used.
If upload fails, check the selected board and port; some boards require a BOOT-button upload procedure.
If keyboard input is not received, test in a plain text editor and verify the native USB configuration.
If touch input is not recognized, the target device may not support the HID digitizer interface used by the sketch.
License
No license has been selected yet. Add a license before redistributing this project or accepting external contributions.
