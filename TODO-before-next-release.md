Regressions
-----------

Features
--------

Issues/bugs
-----------
- Fix MIDI-out listing of devices in Catapult on non-Windows systems (see patch in the mail).
- Windows MIDI-out code is buggy, for example using global variables for per-pluggable data; try to use the Linux/OSX shared code on Windows too [code: Maarten, test: Manuel]
- Shared MIDI-out code splits large sysex messages since OSX has a size limit, but this seems to cause problems with MT32 emulation on Linux; maybe the splitting should be done on OSX only [code: Maarten, OSX test: ?]

Documentation
-------------
- Finalize release notes [Manuel]

DONE
----
- If still applicable: stop building XP compatible binaries, as they do not seem they can be trusted. Also update the Visual Studio project files to build without XP support by default (i.e. revert 7029d63e2ae4329d181b5ddd7b7ccba0cf4cd247) [Patrick/Manuel]
- document type_via_keybuf / default_type_proc
- Epson Chakkari Copy - added some hints in the XML file. Hardly anyone will use it, so I didn't bother to add it to the manual.
- Add GCW Zero to build, replacing Dingoo A320 support (which was unusable anyway because the toolchain's GCC is too old) [Maarten]
- Everything Dingoo should be converted for GCW Zero, also check other manuals than Compilation Guide, e.g. key bindings in User's Manual
- Check whether we should update documentation
  - description of MIDI pluggables under Linux (section 7.2 of User's Manual)

--------------

Postponed
---------
- improve ease of 3rdparty lib upgrading [mth]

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
-   READ-DMK.COM isn't working for Microsol yet (wouter: I prefer not
    to tie the state of READ-DMK to a release of openMSX)
-   READ-DMK.COM needs 2 physical drives (wouter: I don't plan to work
    on this any time soon. Getting help on this tool would be greatly
    appreciated.)
-   Running read-dmk on a Gradiente Expert 1.1 with Microsol caused VRAM
    corruption on openMSX, but not on the real system. Note that with
    openMSX 0.10.1-RC1 I simply get a hangup when the program is going
    to do something.

### Accepted

-   No binary for Mac OS X 10.6 (or earlier), including 32-bit or PPC
    support. PPC support is impossible now, by the way. We accept this,
    it's way too much work to get this solved.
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