Regressions
-----------
- Catapult build for Windows is broken (again): when starting up it complains it cannot load the resources
- vsync/fastforward related stuff:
  - ~~during recording it's not possible to speedup emulation with fastforward, but it is possible with throttle. This was always like this, but it's a user-experience regression because F9 is now bound to fastforward instead of throttle.~~
  - ~~fix "fastforward affects chip state of OPLL"~~
  - fix "OSD elements like reverse bar limit speed", apparently even fully invisible OSD widgets (like reverse bar) cause page flips, which slow down the speed in fast forward mode.  (Wouter: it's a missed optimization in the rendering code, not a regression. I propose to not fix this before the release)
  - ~~fix "maxframeskip=0 limits the turbo/fastforward": because of the current formula with the scaling, it goes wrong when the value is 0. Suggested approach by grauw: instead of `turboMultiplier * maxframeskip`, the formula should be `turboMultiplier * (maxframeskip + 1) - 1`. So if sped up x20 with a maxframeskip of 0, it should render every 20th frame, iow be allowed to skip 19 frames.~~
  - ~~fix 'no frames rendered at all when reverse bar is off' during full throttle~~
  - ~~change icons~~
  - update OSD menu:
    - ~~add turbospeed setting~~
    - (remove frameskip settings)
  - change wxCatapult:
    - ~~setting name change~~
    - ~~replace minframeskip slider with fastforwardspeed slider~~
    - (remove frameskip sliders)
    - update screenshot of Misc Control tab in manual
  - change Python Catapult
    - ~~setting name change~~
    - (remove frameskip sliders)
    - add fastforwardspeed slider
- Automatic build of Catapult is broken, when migrating to wx3.
- See [[SDL2 migration TODO]]

Features
--------

Issues/bugs
-----------

Documentation
-------------
- Review draft release notes [all]

DONE
----
- Current Catapult build is broken (W7/64): https://drive.google.com/file/d/129taG_SJk_MRsUDSqoc9g176-bSn3g2M/view
- Remove/update Compilation Guide parts on Android, because it's mostly obsolete. --> Marked as 0.15.0 only.
- Maybe remove the now obsolete build scripts for Android? --> Removed.
- Mapper type of Sammy Lightfoot (Coleco) is wrong. Apparently the database scripts change 0x8000 (which is an alias for Normal8000) to Normal. -> fixed manually
- CAPS lock key not released on macOS, see https://github.com/openMSX/openMSX/issues/1261
- Font hinting got broken in the console/OSD, see https://github.com/openMSX/openMSX/issues/1262
- Fix/improve full screen and grab input on Mac and Linux
  - See issue [#764](https://github.com/openMSX/openMSX/issues/764) for the origin. In 4d3d400 we made a workaround for that. But that gave later a problem on Mac and we reverted it in b73b136b7d1c17d966f3f4c7dabcc2c9b279a869. But that made the problem appear on Linux/Windows (IIRC). So after returning from full screen, grab remains active.
  - Status: works on Linux and macOS and Windows
- Mouse cursor seems to wrap around when grabbed when making large host mouse movements. See [#764](https://github.com/openMSX/openMSX/issues/764) and [#892](https://github.com/openMSX/openMSX/issues/892). It's not related to grab (#764), but found when testing.
- Key repeat in OSD menu broken, see [#1255](https://github.com/openMSX/openMSX/issues/1255)
- Fix handling of files with Tcl-sensitive characters in OSD menu where currently present file in a media slot is shown
- Victor HC-95A machine isn't working anymore due to memory alignment restrictions changes. See [#1221](https://github.com/openMSX/openMSX/issues/1221).
- Binding to LALT/RALT/LCTRL/RCTRL broken ([#1202](https://github.com/openMSX/openMSX/issues/1202))
- CPU usage regression with SDLGL-PP ([#1245](https://github.com/openMSX/openMSX/issues/1245))

--------------

Postponed
---------
- Migrate user directory on Windows and macOS to location more suitable for that OS. See [#1246](https://github.com/openMSX/openMSX/issues/1246) and [#1247](https://github.com/openMSX/openMSX/issues/1247).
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