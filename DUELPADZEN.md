# DuelPad Zen 16 – Mayflash MagicBoots S5 PS5 Compatibility

## Project Overview

This project is an unofficial port of GP2040-CE v0.8.0 Beta 1 for the DuelPad Zen 16, developed to enable compatibility with the Mayflash MagicBoots S5 on PlayStation 5.

The original firmware installed on my DuelPad Zen 16 was GP2040-CE v0.7.11. When using the MagicBoots S5, the controller would initially work on PS5 but stop responding after approximately eight minutes due to an authentication issue.

Since GP2040-CE v0.8.0 Beta 1 introduced MagicBoots S5 support but did not provide a precompiled firmware file for the DuelPad Zen, I decided to port the original DuelPad board configuration to the newer firmware and compile a custom build.

## Tested Hardware and Software

| Component | Details |
|---|---|
| Controller | DuelPad Zen 16 Steel Edition |
| Microcontroller | RP2040 |
| Authentication adapter | Mayflash MagicBoots S5 |
| Adapter firmware | V1.08 |
| Original controller firmware | GP2040-CE v0.7.11 |
| Custom firmware base | GP2040-CE v0.8.0 Beta 1 |
| Firmware build commit | 5d349f9 |
| Platform | PlayStation 5 |
| Game tested | Tekken 8 |
| Testing date | 7 December 2026 |

## Changes Made

The original DuelPadZen board configuration was retrieved from GP2040-CE v0.7.11 and adapted to work with v0.8.0 Beta 1.

The following changes were made:

- Restored the original DuelPadZen board configuration.
- Preserved the original GPIO button mappings.
- Preserved the USB passthrough configuration.
- Adapted the RGB lighting configuration to the new lighting system.
- Preserved the original OLED display layout and added the required layout names.
- Modified the GitHub Actions workflow to compile firmware specifically for the DuelPadZen board.
- Used the existing MagicBoots S5 authentication implementation provided by GP2040-CE.

The firmware was successfully compiled using GitHub Actions.

## Installation Guide

**Warning:** This is an experimental firmware build based on a beta version of GP2040-CE. It has only been tested on my own DuelPad Zen 16. Installing firmware always carries some risk.

### Step 1 – Back Up Your Controller

Before installing the firmware, enter the GP2040-CE Web Configurator and create a backup of your existing configuration.

Keep a copy of the original DuelPadZen firmware in case you need to revert to it.

### Step 2 – Update the MagicBoots S5

Update the MagicBoots S5 to firmware V1.08 using the official Mayflash firmware updater.

Make sure the MagicBoots S5 is operating in PS5 mode, indicated by a white LED.

### Step 3 – Perform a Clean Installation

A clean installation was necessary in my testing.

Initially, installing the custom firmware over v0.7.11 resulted in authentication issues and inconsistent directional inputs.

The following procedure resolved these issues on my controller:

1. Disconnect the MagicBoots S5.
2. Enter BOOTSEL mode by holding SELECT + START + UP while connecting the DuelPad to a PC.
3. Copy the official flash_nuke.uf2 file into the RPI-RP2 drive.
4. Allow the drive to disappear and reappear.
5. Copy GP2040-CE_0.0.0_DuelPadZen.uf2 into the RPI-RP2 drive.
6. Allow the controller to finish installing the firmware.
7. Disconnect and reconnect the controller in Web Config mode by holding START.

Flash Nuke completely erases the existing firmware and configuration. Ensure that recovery firmware and configuration backups are available before proceeding.

Do not restore the old configuration backup when testing the new firmware.

### Step 4 – Configure USB Peripheral Mapping

Open the Web Configurator at:

http://192.168.7.1

Navigate to Configuration > Peripheral Mapping.

Verify the following settings:

| Setting | Value |
|---|---|
| USB0 | Enabled |
| D+ | GPIO 22 |
| D- | GPIO 23 |
| Enable 5V | Unset |

These settings are specific to the DuelPadZen board and should already be configured in the custom firmware.

### Step 5 – Configure PS5 Input Mode

Navigate to Settings > Input Mode Settings.

Configure the following:

- Current Input Mode: PS5
- Authentication Settings: Host USB
- Switch Touchpad and Share: Off

Save the settings and reboot into Controller mode.

### Step 6 – Connect to PlayStation 5

1. Disconnect the DuelPad from the PC.
2. Ensure the MagicBoots S5 is in white LED mode.
3. Insert the MagicBoots S5 into the USB passthrough port on the DuelPad.
4. Connect the DuelPad to the PS5.
5. Select your user profile.
6. Launch Tekken 8 and test the controller.

Do not switch the MagicBoots operating mode during the initial connection test.

## Testing Results

The following functionality was tested on my DuelPad Zen 16:

| Test | Result |
|---|---|
| Firmware compilation | Passed |
| Firmware installation | Passed |
| Web Configurator | Passed |
| Windows XInput | Passed |
| PS5 controller recognition | Passed |
| Directional inputs | Passed |
| Attack buttons | Passed |
| Electric Wind God Fist | Passed |
| Wavedashing | Passed |
| OLED mini-menu | Passed |
| Initial eight-minute timeout test | Passed |
| USB reconnection | Passed |
| Approximately 30 minutes of gameplay | Passed with one intentional reconnection |

After performing a clean installation, the controller remained responsive beyond the original eight-minute timeout.

I subsequently played Tekken 8 for approximately 30 minutes, with one intentional controller disconnection and reconnection. No further authentication-related disconnections were reported during this session.

## Issues Encountered During Development

The following issues were encountered before the successful clean installation:

- Eight-minute authentication timeout.
- Inconsistent directional inputs in native PS5 mode.
- Authentication indicators not consistently appearing on the OLED.
- Configuration compatibility issues suspected when upgrading directly from the older firmware.
- Unfamiliar input behaviour following the configuration reset.

A clean installation using Flash Nuke, followed by manually configuring the necessary PS5 settings, resolved the main issues observed during testing.

The exact underlying cause of the original authentication failure has not been conclusively established.

## Known Limitations

- This firmware is based on GP2040-CE v0.8.0 Beta 1.
- Testing has only been performed on one DuelPad Zen 16 Steel Edition.
- Compatibility with other DuelPad models and hardware revisions has not been verified.
- Long-term authentication stability requires further testing.
- Input latency and polling consistency have not been independently measured.
- All RGB lighting associations and advanced controller features have not been exhaustively tested.
- Compatibility with other PS5 games has not been verified.
- This is not an official release from DuelPad, Mayflash or the GP2040-CE development team.

## Firmware Download

Firmware filename:

GP2040-CE_0.0.0_DuelPadZen.uf2

The 0.0.0 version label is generated by the build system for this custom build. The firmware is based on GP2040-CE v0.8.0 Beta 1.

Build commit: 5d349f9

Firmware downloads will be available through the Releases section of this repository once published.

## Future Improvements

- Conduct longer gameplay and authentication stability tests.
- Test compatibility with additional PS5 fighting games.
- Verify all RGB lighting mappings.
- Measure input latency and polling consistency.
- Collect feedback from other DuelPad Zen users.
- Investigate contributing the updated board configuration to the upstream GP2040-CE project.

## References and Acknowledgements

This project is based on the original GP2040-CE open-source firmware.

- [GP2040-CE Official Repository](https://github.com/OpenStickCommunity/GP2040-CE)
- [GP2040-CE Official Documentation](https://gp2040-ce.info/)
- [GP2040-CE Installation Guide](https://gp2040-ce.info/installation/)
- [Mayflash Official Website](https://www.mayflash.com/)
- [Mayflash MagicBoots S5 Video Guide](https://www.youtube.com/watch?v=BsE_2c2YUkI)

Credit goes to the GP2040-CE developers, original DuelPadZen board configuration contributors and Mayflash for their work on controller compatibility.

## Licence

This project retains the original GP2040-CE MIT licence and copyright notices.

The original authentication implementation belongs to its respective upstream contributors. This project focuses on adapting the DuelPadZen hardware configuration and building compatible firmware.