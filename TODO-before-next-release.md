Regressions
-----------

Features
--------
- Update VGM recorder script (by niek)

Issues/bugs
-----------

Documentation
-------------
- Write final release notes [Manuel]

DONE
----
- Reverse desyncs on Colecovision. E.g. record some gameplay of Atari's Galaxian and replay it. Results are different depending on when you press the reverse hotkey --> Fixed until proven otherwise...
- Vampier reported vague reverse issues. Needs clarification. --> Cannot be reproduced, so rejecting.
- Android build is broken --> Fixed for now, although it's very fragile... let's hope Alex can reproduce the build for the Play Store
- Release and integrate a new C-BIOS build :)
- Check OPL4 fixes for regressions (by Meits)
- Pattern modes do not work on Android: heavy graphics corruption and crashes -> solved by Wouter by removing the ARM assembler code
- On Android, sound seems to be delayed compared to visuals. -> not a regression, same as on openMSX 0.14.0.
- eimaster reports on the forum that his OSD buttons don't work anymore in Android. I can't reproduce this. -> no response and not reproducible -> not a release issue
- No graphics on macOS with latest Xcode, see https://www.msx.org/forum/msx-talk/openmsx/openmsx-problems-when-built-with-xcode-101-on-macos-1014 -> this problem cannot be easily solved, but only affects people building openMSX with the newest xcode. With the previous version building and running is fine. The SDL2 branch doesn't show this problem anymore, after upgrading to SDL 2.0.9.

--------------

Postponed
---------
- improve ease of 3rdparty lib upgrading [mth]
- Windows MIDI-out code is buggy, for example using global variables for per-pluggable data; try to use the Linux/OSX shared code on Windows too [code: Maarten, test: Manuel]
- Shared MIDI-out code splits large sysex messages since OSX has a size limit, but this seems to cause problems with MT32 emulation on Linux; maybe the splitting should be done on OSX only [code: Maarten, OSX test: ?]

[wouter] All these items have already been postponed one or more
releases. Why would the next release be any different? How can we make
the lists below shorter? Can some items be deleted or moved to low
priority bug reports/feature requests?

### Bugs/features

-   On Mac the TAS hotkeys are useless.
-   Improved VDP timing breaks some software that works on real CIEL MSX2+ Turbo, see
    https://github.com/openMSX/openMSX/issues/865. Workaround: enable the too_fast_vram_access setting

#### READ-DMK.COM related

-   How can we help users by shipping binaries for DMK support tools?
    They're currently not built... (Workaround: put binaries on the
    sf.net temp dir...)
-   READ-DMK.COM isn't working for Microsol yet
-   READ-DMK.COM needs 2 physical drives
-   Running read-dmk on a Gradiente Expert 1.1 with Microsol caused VRAM
    corruption on openMSX, but not on the real system. Note that with
    openMSX 0.10.1-RC1 I simply get a hangup when the program is going
    to do something.

### Accepted

-   Cursor keys are not working on the Android port (only joystick is
    supported) - workaround is to use the Hacker's keyboard.

### Documentation

-   Update Contrib/openmsx-control-socket.cc for SSPI (TODO by mfeingol)
-   Document how NekoLauncher openMSX can be setup easily for Mac users,
    see also [this MRC thread](http://www.msx.org/forumtopic10485.html)
    (TODO by Mac dev (FiXato?))

### Mobile Device support (Android/OpenDingux/OpenPandora)

-   Integrate patches from SladeCraven for OpenPandora support (mth has
    the patches)
-   Move FPS toggle from toys to video menu?
-   Move frameskip to video menu?