# Open
* [Manuel] In the debugger the toolbar should just be attached to the disassembly view. That's where you expect it, I think. It's not so comfortable that you have to open it separately.

# Discussion
* [Manuel] I had several issues to get focus back on the MSX input with the keyboard, especially when using the console. I had to reopen the console (first attempt on F10 didn't do anything, second attempt opened the console) and close it to get focus back on the MSX.
    * [Wouter] Can you elaborate? How did the the MSX loose focus? I assume it's because you were interacting with an ImGui widget, thus via the mouse. The normal way to give focus back to the MSX is to click in the MSX window.
    * [Wouter] Alternatively we give focus back to the MSX when the console widget is closed (so typically by pressing F10 once or twice). The use case I had in mind here was to be compatible with the interaction use-cases of older openMSX versions: you're playing an MSX game, you open the console (e.g. to insert a different disk), you close the console, and then you expect the MSX to regain focus.
    * [Wouter] Can you make a suggestion for how we can improve the focus?
* [Manuel] make the display user friendly. E.g. not "carta" but "Cartridge slot A". Not "joyporta" but "Joystick Port A". Not "joystick 1" but the actual device name. In other words: please take a look at how this was done in the OSD menu.
    * [Wouter] I can understand why it's done like this for the OSD menu. But in ImGui we can make different tradeoffs. I'll take the "Connectors" menu as an example. Currently it indeed shows "joyporta" instead of "Joystick Port A". But when you hover over this name you do get a tool tip with "MSX Joystick Port A". Tool tips were not possible in the OSD menu.
    * [Wouter] I fully agree we should make the GUI user friendly, but I also want to make it "compact" (see also some other items). Therefor I show the compact name by default, but you can easily obtain the full name when needed. A good example is "magic-key" vs "Dongle used by some Japanese games to enable cheat mode". I think we do want to show the former instead of the latter. And if the user doesn't know what "magic-key" does, he can easily get more info by hovering. I'd also like to avoid that we have to maintain extra string descriptions in the GUI.
* [Manuel] I think by default, the disassembly view should follow the PC. That's what you normally want, right?
    * [Wouter] You mean the "right-click > Follow PC while running" option, right? The intention is indeed that at all 'relevant' moments (e.g. break, step, backward-step (when the bug below is fixed), ...) the disassembly view indeed scrolls to the PC. The option is only to constantly update the scroll position, also when the MSX is running. Personally I found a constantly scrolling disassembly view too distracting. I can of course close the view when I'm not actively using it. And I don't mind flipping the default, it's just not my personal preference. 

# Confirmed, to be fixed
* [Manuel] I had follow PC enabled, but after a step back with a big jump backwards, the PC wasn't shown in the window. So, follow isn't always working properly.

# Fixed
* [Manuel] When debug break is active, typing in the console feels very slow. Also when power is off.
    * [Wouter] Fixed in [3a5a0622](https://github.com/openMSX/openMSX/commit/3a5a062258342736ff2bbd652200beb1ac4224db). See commit message for details.
