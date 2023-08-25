# Bugs, to be fixed

# Strong points the OSD menu had, which we should recreate in the DearImGUI user interface
* when selecting machines or extensions, a lot of info is immediately shown (while selecting) about the item so you know which one you want. This makes it very quick to find the right machine/extension. Most of this is added already (the meta-data), but the following are still missing: 
  * amount of RAM
  * amount of VRAM
  * VDP type
  * number of cartridge slots
  * for extensions, it isn't show yet whether it's working or not (for machines it is) - with the possible error
* quick overview of all media slots and what's in them
  * e.g. you can see all cartridge slots and what's in them (either ROMs or extensions) and also a display of I/O only stuff
  * [Wouter] When hovering over the "Media > Disk Drive A" menu entry, a new sub-menu fold open and at the top this shows the currently inserted disk. Without any clicks, just moving the mouse down, you can see the same for the cartridge slots and the IO extensions. Isn't that sufficient? If not then please make a prototype/mock-up for how the media/extension stuff should be organized. 
* user friendly display of things (see elsewhere on this page), for slots, media (using softwaredb), etc.
  * Contents of a cartridge slot is displayed by the human readable extension name (manufacturer name + type + name) or the human readable name from the softwaredb in case of ROM files
  * In the machine list and extension list, we do not show the extension file names primarily, but the manufacturer name + type + name.
  * In the info about the machines or extensions, don't show the XML keys or Tcl dict keys, but English (e.g. release_year must be Release year, see mapping in OSD-menu).
* contains a user friendly way to reassign the joystick mapping, see e-mail discussion about what this looks like in OSD-menu.
    * [Wouter] Agreed. But I won't implement this (I can't test). I can of course help.
    * [Manuel] Please implement this anyway (or the basics) and I'll test it and fix where necessary... 
* access to specific toys (toggle_* scripts)
  * Suggest to add them to a Tools menu entry (either reimplemented in DearImGui or the Tcl version): toggle_fps, toggle_frame_counter/toggle_lag_counter (or TAS mdoe switch), toggle_sprite_locator (or perhaps add to debugger, if not already there?), toggle_vu_meters (but I'd really like to reimplement that properly in Dear ImGUI with actual sound output data) and perhaps move some non-settings from Settings->Misc like OSD keyboard and perhaps the audio channel recorder (looks strange under sound settings).
* paths are showing the last part, so you can easily find the proper disk image (the disk number is often at the end of the filename). You don't want to resize GUI windows because you can only read the first part of a path... which is the least descriptive.
* slot display shows also the MSX slot number
    * [Wouter] Can you make a suggestion for where to show the slot number in the current Gui?
* when unknown ROMs are selected, you get a list of mappers to select (or AUTO to guess, which is the default selection)
* Dir-as-disk support (now missing in the Media -> drives menu)

# Open
* [Wouter] ImGui is not usable in fullscreen mode, because there we permanently hide the host cursor.
    * I don't know what a good solution could be.
    * [Manuel] Most GUIs can also be operated without mouse. The OSD can also be operated completely without it, as it was kind of started for the Dingoo A320, which doesn't have mouse or touch. I already saw that lots of things can be controlled with keyboard only in ImGUI (TAB, cursor keys, space). Just make use of that? Also, you could show the cursor once the input focus is not "the MSX".

# Missing features, ideas
* Change order of media to what is available on most machines: cartridge slots, tape deck, disk drives, hard drives, laserdisc
* Add all settings/features that are also present in the old and less old (PyQt) Catapult, which are still relevant, see lists elsewhere
* Make an ImGUI version of the toggle_info_panel OSD script. This shows some useful info about the currently running machine. Or show this somewhere else in some kind of status bar? (Or under the Machine menu entry?)
* Help menu
    * I had a wild idea to convert our manuals to markdown and then show them in openMSX itself. Unfortunately the 'ImGuiMarkdown' widget I'm currently using is not yet advanced enough for that use case (e.g. links to different sections in the same document aren't supported). We could extend that, but it's probably not the most efficient use of our time. Linking to the existing HTML pages is good enough (external links are already supported, they start the systems default HTML viewer).
    * The text in the 'about' menu should be replaced with something more meaningful.
    * Maybe we need a (mini) tutorial on how to use "Dear ImGui", especially the docking part (e.g. search and link to an existing tutorial). Or we could record a small video ourselves where we show how to customize a [debugger layout](https://user-images.githubusercontent.com/6695233/252324472-4307fcd3-4f1c-4d6d-add6-5ed5920af6de.png). That way we bypass the need to program a default layout ourselves.
        * [Programmatically pre-docking windows](https://github.com/ocornut/imgui/issues/5778) seems possible. There is example code, but it requires using 'unstable' parts of the Dear ImGui API. The main Dear ImGui developer also advises against it.
* [David] Define multiple "modes" for the GUI. E.g. "beginner" and "advanced". In beginner-mode stuff like the debugger will be hidden from the GUI.
    * To keep the implementation manageable the advanced mode will be a strict super-sets of the beginner mode. We will only hide items, but keep the layout otherwise identical. That way we don't have to design, and test, multiple GUI's.
    * The beginner mode should also show some extra labels with info that only beginners might need. These labels should be hidden for advanced users. For instance, an extra label in the media menu that states something like 
      > "Available media depend on the select MSX machine. For instance most MSX1 do not use disks, while MSX2 or higher all have diskdrives. Change the MSX machine if the media you're looking for isn't present" (Note from Manuel: this isn't even true: there are MSX1's with disk drives and MSX2's without.)
* [David] Add extra _this-is-interactive_ indicator for text fields.
    * The flat UI design that imgui uses doesn't realy show that a text field can be edited. The only indication now is that the cursor changes to an I-beam during a hover over of the mouse. If the background would change color like buttons do, or an extra rectangle around the textfield would apear this would highlight to possibility to interact.
        * [Wouter] (I think) the idea is that editable text has a blue background, while static text has a black background. (I think this applies in general to interactive vs static widgets). Can you point to an example where this isn't the case?
* [David] Have textfields used for numerical input understand decimal and hexadecimal inputs
    * mostly spoiled from other programs, but it would be nice if entering 100 or 0x64 or #64 would be allowed in the memory viewer. I'm even more spoiled and would like it if I could enter '2*12+0x8000' as address...
        * [Wouter] Good idea. And we do already follow this rule a bit, e.g. a breakpoint address can be entered as `0x5f`, `95` or `CHMOD` (when the appropriate symbol file is loaded). It would be good to give a list of locations where we don't yet do this.
* Add support for missing symbol file formats (HiTech-C, asmsx, VASM).
* Add real VU-meters for audio chips (based on the actual sound output). Or even a scope-display. The GUI is fast enough for it.
* [David] debugger sessions are missing. 
    * Currently using the debugger requires a large amount of setup each time I launch openMSX
        1. Load the symbol file
        2. Re-enter all breakpoints/watchpoints that I want to check
        3. Have the memory viewer set to the correct address
    * It would be nice if the debugger would save the used symbol files and reload them automatically when openMSX is launched. Specifying them on the CLI could be a sufficient first step for me. Now I created a softlink called 'aaaa.asm' to my sym file just to open it faster in the filebrowser...
    * The breakpoints that I enter use the symbols from the symbol file, when saving the breakpoints these names should be used, since after a recompile from the program I'm testing these labels could have new addresses.
* [David] Symbols depending on current memory layout/slot selection/active rompage in cartridge. I'm currently working on a bigger project, and several routines have the same address but in different rompages, having the correct symbol name would be nice. At the moment if multiple symbols have the same value you're never sure if you see the correct name. Of course, if there are multiple rompages that have routines at the same address, you are never sure if you display the correct label especially if you have some interslot call routines (Remember the MSX BIOS :RST #30,DB destslot,DW destaddress). But otherwise when stepping through your code that you are debugging using the symbolnames with regards to the current slotlayout should be "close enough".
* [David] Extra wizard for most common breakpoint conditions. Now you can enter any TCL string, but even a simply dropdown list with some common expressions that you can alter would be nice, stuff like "[reg A] == 0" and the other examples currently in the manual.
* [David] Some compilers can create not only a symbol file but a file that contains both input source and the addresses + bytes code generated. Use this as input for the disassembler would make debugging much eassier since this file will include the correct labels, the comments etc etc. Only problem is that one address can run over multiple ascii lines..
* Add (more) tools to the menu:
  * Video recording tool
  * Audio recording tool (channel recorder)
  * (Partial) disk manipulator GUI, e.g. to import files, save as dsk, create empty disk image, etc. - as already present in the PyQt Catapult
  * TAS tools (see TAS mode)
  * Screen shot
  * slot map
  * iomap
  * Trainer
* Add special settings:
  * file pools
  * PSG profile
* Explicit save/load settings?
* (As requested by some users): allow users to add a button in a custom buttons panel, define its label and color and a Tcl/console command that must be executed when clicked.

# Tweaking
* Tweak initial size, position of the windows:
    * From one session to the next, 'Dear ImGui' is very good in remembering the size, position, docking, ... status of the different windows. Or the width of the columns in a table, etc. This is a very nice feature.
    * Though a disadvantage is that, when you're still developing a new window, so changing the layout, adding new sub-widgets etc, you're typically not testing against the initial state but against the previous saved state.
    * From time to time we should delete our 'imgui.ini' file and tweak the initial parameters of the windows.

# Strong points the OSD menu had, which we will not (or should not) recreate
* long items are automatically scrolled.
    * Was a hack for the OSD infrastructure, would be weird in a 'real' GUI. If a long item isn't readable then point it out specifically, and then we can add scroll bars.
* shows the current machine, as we're operating on that one (e.g. when changing media, extensions, pluggables etc.)
    * Current machine is shown at the top in the 'Select MSX Machine' (fold open the 'Current machine' tree-node to see all details). Isn't that sufficient? If not then please create a mock-up for how it should look.
      * The only viable solution I see is to put all machine-specific stuff under a single top-level 'machine' menu, containing Media and Connectors (at least). But that's probably going to hinder very common use cases elsewhere. I guess we should skip this.

# Features Catapult has, which we might want to have (and are not implemented yet?)
* FPS indicator in status bar
* power button
* Ren-Sha Turbo control
* Setting of printer log file
* MIDI in and out setting (including input and log files, but I guess that is not too useful)
* Sample in setting (including input file)
* Z80/R800 CPU frequency setting

# Features the PyQt Catapult has, which we might want to have (and are not implemented yet?)
* Tape deck controls with time counter (current/length).
* Z80/R800 speed setting
* Disk manipulator GUI
* Cheat finder GUI
* Trainer selection GUI

# Useful, but not necessary for a first release
* [David] Allow to open multiple debug windows of the same type.
    * [Wouter] Already possible for the hex viewers, not yet for stuff like disassembly view, etc.
* Add support for translation of the GUI to other languages. E.g. Spanish or Japanese would probably be interesting for many users.

# Good ideas, but not easily implementable in (the current version of) Dear ImGui
* all lists allow a quick select/search by pressing the first letter. E.g. if I press "P" the list scrolls to the first item that starts with "P".
    * [Wouter] I tried, but currently it's not easy to customize ImGui widgets with extra keyboard functionality. There is work being done (in upstream Dear ImGui) to improve this, but it seems it progressing slowly. This [issue](https://github.com/ocornut/imgui/issues/2637) talks about it.
    * The reason why this isn't part of the standard Dear ImGui ListBox/ComboBox is that those widgets don't need to contain (only) text (and also not necessarily sorted). So in general ImGui can't always know what keyboard input should do.
    * Some 3rd-party widgets, for example the FileDialog, **do** support this behavior. Including some 3rdparty [ComboBox widgets](https://github.com/ocornut/imgui/issues/1658), though these are highly specific, we need something more general. We could modify that code, but it's basically a re-implementation of the internal ImGui ComboBox. It makes heavy use of internal/private ImGui stuff, and thus may break when upgrading to a newer ImGui version. For now I prefer to not go in this direction.
* Various items refer to a pre-defined layouts, for example for the debugger (pre-docking the debugger toolbar on the disassembly view etc). Here's an [example image](https://user-images.githubusercontent.com/6695233/252324472-4307fcd3-4f1c-4d6d-add6-5ed5920af6de.png).
    * Technically this might be possible, though the main Dear ImGui developer advises against it. See [this thread](https://github.com/ocornut/imgui/issues/5778).
    * Maybe we can instead solve this via examples and documentation. Maybe even a screen-capture-video of how to construct the layout in the previous example image (and ideally more than one example, to show that people can really customize the layout for their specific use case).
      * I don't think this is very easy to set up for most users... Can we help them better? E.g. by some default setups that can be loaded?

# Fixed or done.
* [Manuel] When debug break is active, typing in the console feels very slow. Also when power is off.
    * [Wouter] Fixed in [3a5a0622](https://github.com/openMSX/openMSX/commit/3a5a062258342736ff2bbd652200beb1ac4224db). See commit message for details.
* [Manuel] make the display user friendly. E.g. not "carta" but "Cartridge slot A". Not "joyporta" but "Joystick Port A". Not "joystick 1" but the actual device name. In other words: please take a look at how this was done in the OSD menu.
    * [Wouter] Done for the "Connectors" menu.
* [David] Symbol file needs lower case _equ_ and currently doesn't recognize _EQU_ in uppercase as produced by sjasm(plus)
* [David] In the disassembly window the mnemonics column doesn't  work well with long labels. I got lines like **ld (debugenemy** and that's it, no 'ld (debugenemy_previous_gravity_value),hl' even after resizing the window to make it fit.
* [Wouter] The (ImGui) OSD icons were broken (when starting openMSX for the first time):
    * They happened to work fine for me because I had the correct settings in my 'imgui.ini'.
    * Also many tweaks to the default appearance and to the OSD-icon-configuration-window. 
* [David] Allow to open multiple debug windows of the same type.
    * [Wouter] Implemented for the hex-editors, not yet for the other debugger-widgets (disassembly, bitmap viewer, ...).
* [Manuel] Partially blurry fonts on Manuel's PC. Already visible in the very first version. Unclear when fonts are blurry and when not.
    * [Wouter] Fixed in `imgui_impl_opengl3.cc`. I opened an [upstream issue](https://github.com/ocornut/imgui/issues/6606) . I'll keep an eye on how it gets fixed upstream (and then adjust our code).
* [Wouter] OSD icons are wrong after changing the `scale_factor` setting.
    * Fixed by reusing the same openGL context when resizing the window (so that e.g. textures remain valid).
* [Manuel] I had follow PC enabled, but after a step back with a big jump backwards, the PC wasn't shown in the window. So, follow isn't always working properly.
    * [Wouter] Fixed in [efb98fb9](https://github.com/openMSX/openMSX/commit/efb98fb9047fffcadc9a825ab7479f2ca043b5ae).
* [Wouter] There's still something wrong with (repeated?) keyboard event handling.
    * To reproduce:
        * Open an ImGui widget which needs keyboard input. For example the 'Debugger > memory' widget.
        * Click on a byte, and then keep holding down a key (e.g. '1' to edit, or 'cursor down' to scroll).
        * In some cases this event is (also?) passed to the emulated MSX.
        * The correct behavior should be that ImGui fully consumes this keyboard event.
        *
    * Fixed in [56499b29](https://github.com/openMSX/openMSX/commit/56499b291371551f96ef34b70f9e0cd85786f0c2).
* [David] Add location indicator in background of memory viewer.
    * When you edit data in the memory viewer or enter an address directly it is clear which byte you're looking at. However, if you continue debugging your program the memory viewer looses focus, and you do not have any indication anymore of the byte you were monitoring. So simply have the background of this byte in a slightly different color will help tremendously in finding the byte you're interested in during a debug session. 
        * [Wouter] Implemented in [7b4c7330](https://github.com/openMSX/openMSX/commit/7b4c73304447490d2c9301b33004cd133cfc7ae5).
* Menu to insert extensions
    * [Wouter] Implemented but may need some tweaking. (Though that is covered by other items above).
* lots of control (e.g. media, some settings) in another window outside of the openMSX window. Some streamers liked it, so they don't have to show the menus on their stream (they only show the MSX screen).
    * [Wouter] Can you name specific items for which this is useful and currently missing? E.g. For switching disks/roms this is already possible via the 'advanced' windows. I don't think this is useful for stuff like changing settings: you typically set these up once before playing a game, not during a game.
    * Maybe we can make it possible to undock the main menu bar?
        * Done, it's now possible to have no imgui items at all on the main openMSX window (menu bar, icons, reversebar can all be moved outside).
* [Manuel] show the machine info meta-data not after selecting a machine, but *while* you are selecting. So that you get a kind of preview before you actually select. So you can easily run through the list of machines and get info about what you're selecting. See the OSD menu.
    * [Wouter] Done, via tooltip.
* Hard disk images cannot be changed in the Media menu yet
    * [Wouter] Done. Also CDROM images.
* [Manuel] Focus issue with console. One way to trigger: open the console with F10 then close the console by closing the window with the X-icon on the top right. Then no focus on the MSX will be retrieved until opening/closing console again.
  * [Manuel] One idea for focus: always focus on the MSX, unless you activated a GUI window (e.g. by clicking on it). But for the main menu bar, focus should be there when you hover it...
* Missing error handling. E.g. for stuff like insert a non-working extension, a disk image without proper file permissions, ...
* [David] a simple table like the breakpoint table where you can enter arbitrary symbolnames/address and get the values of those. This way you can have a quick overview of variables you are monitoring in your code in a central place with easssy names, instead of picking the values from several memory views. If it could be fancy, I propose a table with columns like:

|symbol or address | size | optionally slot and  mapperpage | value display column   |
|------------------|------|---------------------------------|------------------------|
|inputbyte         |  1   |                                 | 0x41       65      'A' |
|playerlife        |  1   |                                 | 0x03        3       -  |
|shipspeed         |  2   |                                 | 0x4241   16961     'AB'|
|inputstring       |  10  |                                 |           'big string' |
* [Wouter] Implemented the above via the 'Watch expression' debug window. Not exactly the same as requested, but also more general.
* File browser for media starts in the directory of that inserted media (if any).
* [Manuel] I had several issues to get focus back on the MSX input with the keyboard, especially when using the console. I had to reopen the console (first attempt on F10 didn't do anything, second attempt opened the console) and close it to get focus back on the MSX.
    * [Wouter] Can you elaborate? How did the the MSX loose focus? I assume it's because you were interacting with an ImGui widget, thus via the mouse. The normal way to give focus back to the MSX is to click in the MSX window.
      * [Manuel] One way is: open the console with F10 then close the console by closing the window with the X-icon on the top right.
    * [Wouter] Alternatively we give focus back to the MSX when the console widget is closed (so typically by pressing F10 once or twice). The use case I had in mind here was to be compatible with the interaction use-cases of older openMSX versions: you're playing an MSX game, you open the console (e.g. to insert a different disk), you close the console, and then you expect the MSX to regain focus.
    * [Wouter] Can you make a suggestion for how we can improve the focus?
      * [Manuel] we'll have to play with some options. One idea: always focus on the MSX, unless you activated a GUI window (e.g. by clicking on it). But for the main menu bar, focus should be there when you hover it...
* [Manuel] I think by default, the disassembly view should follow the PC. That's what you normally want, right?
    * [Wouter] You mean the "right-click > Follow PC while running" option, right? The intention is indeed that at all 'relevant' moments (e.g. break, step, backward-step (when the bug below is fixed), ...) the disassembly view indeed scrolls to the PC. The option is only to constantly update the scroll position, also when the MSX is running. Personally I found a constantly scrolling disassembly view too distracting. I can of course close the view when I'm not actively using it. And I don't mind flipping the default, it's just not my personal preference. 
* When selecting an extension in the "Cartridge Slot X" window, the extension name is shown twice near the top of the window.

# Features from OSD menu already implemented
* supports adding/removing IPS patches for ROMs
* save states with preview
* quick access to reset button
* keyboard shortcuts to quickly go to the start of a selection list
    * [Wouter] The HOME and END keys work as expected. But I expect most people will use the mouse to drag the scrollbar to the top/bottom.
