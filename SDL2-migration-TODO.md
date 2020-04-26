The following things are currently broken in trunk due to the SDL2 migration and thus need to be fixed before we can release.

* Keyboard input
  * KEY mode input is not 100% yet, there are still quite some commented out key codes. We should take a look what to do with them and remove the commented out lines.
  * CHARACTER input mode has been attempted to be recreated. May need more testing! On Windows: tried on a turboR with my US QWERTY keyboard: repeatedly type " with and without shift. It should output only " or ', but also outputs sometimes : or * . On Linux I sometimes see a '2', but that was also with openMSX 0.15.0.
* Android support
  * Recreation of on-screen virtual joysticks
    * Also involves replacing the extra virtual joystick buttons that were used to trigger the OSD keyboard, console, etc. These buttons were generating keyboard events with keycode WORLD_9x in commandergenius.
  * Migrate the apk-building process to the SDL2 way, as described in http://hg.libsdl.org/SDL/file/b2422f30f0a6/docs/README-android.md
* Fix/improve full screen and grab input on Mac and Linux
  * See issue [#764](https://github.com/openMSX/openMSX/issues/764) for the origin. In 4d3d400 we made a workaround for that. But that gave later a problem on Mac and we reverted it in b73b136b7d1c17d966f3f4c7dabcc2c9b279a869. But that made the problem appear on Linux/Windows (IIRC). So after returning from full screen, grab remains active.
