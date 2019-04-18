### Download files from below links for each model.
* CFA635: https://www.crystalfontz.com/products/document/3767/635_firmware_v2.5_field_upgrade_kit.zip

### *** For CFA635 USB (KU/XES) modules to SERIAL module ***
If you have pins connected to the Display's H1 header, bootloader mode will drive those lines low. 
We recommend that you disconnect any non-critical (for example, RESET) pins before entering bootloader mode.

To put the display into bootloader mode and upload firmware:
  1) Open the utility (fw_send.exe)

  2) In the "Firmware Image" section, click the "Select..." button and choose "cfa635_fw2v5_serial_20181020.blf"

  3) In the "Communications" section, select the connected CFA635.

  4) On the Module Operations section, select "Reset Module into Bootloader Mode".
     After a moment, the module will reset into bootloader mode

  5) In the "Communications" section, select CFA635-USB Bootloader.

  6) On the Module Operations section, ensure "Forced Update" is checked

  7) Click the "Update Firmware" button.

  8) When the module is done it will show the splash screen, you are now using the latest version of the CFA635.

