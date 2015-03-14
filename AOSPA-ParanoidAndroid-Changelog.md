# AOSPA 4+ Changelog [4.4.4]

## R11 - 13 Mar 2015
* All CM11 by armani-dev changes since R18 build:
1.  -Use last armani-dev cm-11.0 kernel
1.  -Added variants for WCDMA and CDMA
1.  -Default camera configuration like in stock rom
1.  -Added option for direct call from contacts app
1.  -Added option to disable proximity sensor during calls
1.  -Fix issues related to usb charge
1.  -Other minor updates
1.  -Adjust speaker gain
1.  -Updates in GPS and network location
1.  -Generic headphones buttons are working again
1.  -Increased speaker gain
1.  -Adjustments in power profile
1.  -Fastcharge enabled (not sure it works)
1.  -Other changes and updates (audio, flashlight, last_kmsg, ...)
1.  -Piston headphones buttons are now working
1.  -Update configuration files (wifi, media codecs & profiles, system props)
1.  -Fix reverse audio channel in video recording
1.  -Buttons backlight settings removed
1.  -Other minor fixes
1.  -Fixed battery drain
1.  -Small changes in media codecs
1.  -Changed caf-new variants for display and media
1.  -Added color calibration control
1.  -Video playback issue fixed
1.  -Wifi display fixed
1.  -Updated blobs

## R10 - 03 Feb 2015
* All CM11 by armani-dev changes since R13 build:
1.  -Lots of kernel updates
1.  -Use caf-new variants for display and media
1.  -New adreno blobs
1.  -Disable zRAM
1.  -Fix bug in interactive governor
1.  -Add vibrator intensity settings
1.  -Enable interactive and conservative governors
1.  -Enable zRAM
1.  -Disable some modules
1.  -Fixes in persist filesystem
1.  -Fixes in power profile
1.  -Touchscreen suspend fixed
1.  -Build kernel from source
1.  -Add ANT+ support (untested)
1.  -Fixes in power profile
1.  -Set mac address properly
1.  -Fix call recording files
1.  -Lower earpiece volume during calls
1.  -Fix capacitative menu button in CM File Manager
1.  -Enable call recording globally (recorded file is still broken)
1.  -Changes in audio files

## R9 - 16 Nov 2014
* Added CM Apollo
* Added UMS (USB Mass Storage) support
* Hide no-sim icon in the statusbar when there's only one sim inserted
* Several SystemUI's FC fixes
* DSB statusbar icons coloring fixed for msim devices
* Several multi-sim related fixes
* Changes in autobrightness values
* Fix sensors on first start
* Update blobs
* Lots of audio changes & improvements (Apollo + DSP Manager)
* Cleanup code
* Update audio blobs and adjust gain
* Disable proximity sensor check on wake up
* Other minor changes

## R8 - 03 Nov 2014
* PA 4.6 BETA 6 ([Official post](http://blog.paranoidandroid.co))
* Several multi-sim related fixes

## R8 - 03 Nov 2014
* Added Card Stack Recents (Android L Style Recents)
* Added OTA support
* Reorganize & Cleanup code
* Big changes in SELinux policies
* Enable disk encryption (not tested yet)
* Several multi-sim related fixes and new features (thanks to Kra1o5)
* Bluetooth related changes
* Adjust audio default gain levels

## R7 - 26 Oct 2014
* Added DSB (Dynamic System Bars)
* Enable mpdecision and ondemand with CPU freqs by default
* Update SELinux (thanks to Kra1o5 & fefifofum)
* Audio effect fixes
* Proximity sensor fixes
* Updated many Spanish translations in Settings
* Reorganize and cleanup code
* Improve signal stability

## R6 - 17 Oct 2014
* PA 4.6 BETA 5 ([Official post](http://blog.paranoidandroid.co))
* Fix low in-call volume at least
* Device tree reorganized
* Update audio
* Update blobs

## R5 - 09 Oct 2014
* PA 4.6 BETA 4 ([Official post](http://blog.paranoidandroid.co/2014/10/08/4-6-beta-4-release-humble-huckleberry/))
* Fix WiFi
* Fix low in-call volume ([Change-Id: I411d1bf1b376fd71a29bc64696feb9f992affda8](https://github.com/AOSPA-legacy/android_packages_services_Telephony/commit/5ac91d2db0bed7963ce014445244ed2720ee5dbf))
* Switch to new display and media (thanks to Kra1o5)
* Switch to new GPS (thanks to fefifofum)
* Update blobs
* Enable the proximity check on screen wakeup
* Do additional misc changes all around

## R4 - 06 Oct 2014
* Fix audio

## R3 - 04 Oct 2014
* Fix the battery icon in the status bar ([Change-Id: I1c9675667a0c22a7e35b98f09a177fcf8609ecb1](https://github.com/AOSPA-legacy/android_frameworks_base/commit/b4dd7825698ea6a773e88e0ddbe5ff9e896e5bd3))
* Fix FCs on reboot after applying a theme using Theme Engine ([Change-Id: I3281b5e865c37b4519d60031856ba787ba8f9c32](https://github.com/AOSPA-legacy/android_frameworks_base/commit/731b66731322f8d8dc8dd7beb2c1132d940cb624))
* Fix the notification and battery LED
* Switch to new display and media (thanks to Kra1o5)
* Implement some device tree changes (thanks to Kra1o5 & fefifofum)

## R2 - 02 Oct 2014
* PA 4.6 BETA 3 ([Official post](http://blog.paranoidandroid.co/2014/10/01/4-6-beta-3-release-solid-strawberry/))
* Fix USB issues regarding MTP and charging
* Fix some apps force closing
* Remove the blacklist button from the Phone app due to missing implementation in AOSPA
* Implement changes in Torch
* Enable an option to unmount the SD card
* Clean up the ramdisk
* Do additional misc changes all around

## R1 - 28 Sep 2014
* Initial public release
