# Requirements
1. The user must be able to map any of his host controller action buttons, direction buttons and analog sticks to
   1. the A and B action buttons and directions of the MSX joystick/controller
   1. the A, B, C, X, Y, Z and direction buttons of the MSX JoyMega adapter joystick/controller
2. It must be possible to also map other button-like (2-state) events to MSX device (joystick/JoyMega) buttons, e.g. a host keyboard event.
2. The mapping is specific for the type of host controller.
   * Inserting the same host controller hardware, should recall the mapping made for that controller.
3. It must be possible to use a host controller (with its mapping) to act as MSX joystick 1 or 2, without having to change the mapping. 
4. It must be possible to use a host controller to act as MSX JoyMega controller 1 or 2.


# Open items
* Should the mapping be specific for an MSX input device or generic?
  * I think specific, but that would mean different mapping combinations per host device per MSX device must be stored.

# Design
* TODO, depending on open items