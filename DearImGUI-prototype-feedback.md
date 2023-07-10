# Open
Remarks from Manuel:
* [Manuel] make the display user friendly. E.g. not "carta" but "Cartridge slot A". Not "joyporta" but "Joystick Port A". Not "joystick 1" but the actual device name. In other words: please take a look at how this was done in the OSD menu.
* [Manuel] I had several issues to get focus back on the MSX input with the keyboard, especially when using the console. I had to reopen the console (first attempt on F10 didn't do anything, second attempt opened the console) and close it to get focus back on the MSX.
* [Manuel] In the debugger the toolbar should just be attached to the disassembly view. That's where you expect it, I think. It's not so comfortable that you have to open it separately.

# Discussion
* [Manuel] I think by default, the disassembly view should follow the PC. That's what you normally want, right?
    * [Wouter] You mean the "right-click > Follow PC while running" option, right? The intention is indeed that at all 'relevant' moments (e.g. break, step, backward-step (when the bug below is fixed), ...) the disassembly view indeed scrolls to the PC. The option is only to constantly update the scroll position, also when the MSX is running. Personally I found a constantly scrolling disassembly view too distracting. I can of course close the view when I'm not actively using it. And I don't mind flipping the default, it's just not my personal preference. 

# Confirmed, to be fixed
* [Manuel] I had follow PC enabled, but after a step back with a big jump backwards, the PC wasn't shown in the window. So, follow isn't always working properly.

# Fixed
* [Manuel] When debug break is active, typing in the console feels very slow. Also when power is off.
    * [Wouter] Fixed in [3a5a0622](https://github.com/openMSX/openMSX/commit/3a5a062258342736ff2bbd652200beb1ac4224db). See commit message for details.
