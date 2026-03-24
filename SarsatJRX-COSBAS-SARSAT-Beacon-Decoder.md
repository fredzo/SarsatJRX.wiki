## _[Version Française](fr/Home)_

# **_SarsatJRX_** Beacon Decoder documentation
This Wiki stores the documentation of F4JRX's SarsatJRX Beacon Decoder.

## Description
SarsatJRX is a COSBAS/SARSAT 406 MHz Beacon Decoder.

It's been developed by F4JRX, emergency radio operator from french civil security association [ADRASEC 31](https://adrasec31.canalblog.com/).
SarsatJRX is meant to be used on the ground to help locating emergency beacons from [COSPAS/SARSAT](https://www.cospas-sarsat.int/) system.

Once connected to an UHF FM receiver tuned to the beacon frequency, SarsatJRX will decode the 406 frames transmitted by the beacon and show its GPS coordinates.
Coordinates can sent to a phone for direction finding, either by scanning a QR Code on SarsatJRX's screen, or by connecting the [[dedicated app|SarsatJRXApp]] to the decoder.

## Getting Started
### Hardware Setup
Check the [[Hardware Setup]] page for instructions on how to connect your SarsatJRX decoder to your receiver.
This page also describes different parts of you decoder.

### Configuration
The [[Configuration]] page will guide you through the basic configuration of the decoder.

### Main Screen
The [[main screen section|User-Interface#%EF%B8%8F-main-screen-overview]] of the [[User Interface ]] page describes the different information available on SarsatJRX's display.

### Direction Finding
Once a frame has been captured by SarsatJRX decoder, if the beacon provided GPS coordinates, those coordinates can ben transferred to a mobile phone for direction finding.
This can be easily done by scanning the QR code on the Map tab of the main screen or by connecting the [[SarsatJRXApp]] to the decoder.

### Connecting SarsatJRXApp
Once your SarsatJRX decoder is up and running, you may want ton connect it to SarsatJRXApp for easier communication with your phone.
Check the [[SarsatJRXApp]] connection page for instructions on how to connect the app to the decoder.

## Battery Management
Procedure for battery recharge is explained in the [[Battery Management]] page.

## Frame Countdown
SarsatJRX decoder provides a frame countdown feature that can help tracking COSAPAS/SARSAT frames.
Those frames are transmitted by beacons every 50 seconds.

## Test Frames
SarsatJRX decoder has onboard test frames available for testing purpose.
Those frames can be simulated by long-pressing the `SarsatJRX` label in the header bar.
Each long-press will trigger the next test frame. The list of available test frames can be found in [[Samples.cpp file|https://github.com/fredzo/SarsatJRX/blob/main/SarsatJRX-code/src/Samples.cpp]].
Please not that test frames are not activated by default, there is a dedicated settings in the [[radio Settings menu|Settings]].

## Settings
There are various parameters that can be adjusted in SarsatJRX decoder.
Check the [[Settings]] page for more details.


