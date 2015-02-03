# AOSPA 4+ Changelog [4.4.4]

## R10 - 03 Feb 2015
* All CM11 by armani-dev changes since R13 build:
 -Lots of kernel updates
 -Use caf-new variants for display and media
 -New adreno blobs
 -Disable zRAM
 -Fix bug in interactive governor
 -Add vibrator intensity settings
 -Enable interactive and conservative governors
 -Enable zRAM
 -Disable some modules
 -Fixes in persist filesystem
 -Fixes in power profile
 -Touchscreen suspend fixed
 -Build kernel from source
 -Add ANT+ support (untested)
 -Fixes in power profile
 -Set mac address properly
 -Fix call recording files
 -Lower earpiece volume during calls
 -Fix capacitative menu button in CM File Manager
 -Enable call recording globally (recorded file is still broken)
 -Changes in audio files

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
