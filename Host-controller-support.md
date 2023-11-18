This is a work in progress. There are probably contradictions and questions that first must be resolved before we can start implementation.

# Requirements
1. The user must be able to map any of his host controller action buttons, direction buttons and analog sticks to
   1. the A and B action buttons and directions of the MSX joystick/controller
   1. the A, B, C, X, Y, Z and direction buttons of the MSX JoyMega adapter joystick/controller
2. It must be possible to also map other button-like (2-state) events to MSX device (joystick/JoyMega) buttons, e.g. a host keyboard event.
3. It must be possible to use a host keyboard mapping for joystick device 1 and joystick device 2, to support a scenario of a 2 player joystick game, without host joystick/controllers available, via the host keyboard.
4. The mapping is specific for the type of host controller.
   * Inserting the same host controller hardware, should recall the mapping made for that controller.
   * Rationale: the button layout is specific of a host controller device and the mapping makes sense for that layout. So: same layout (so: same device type), same mapping.
5. It must be possible to use a host controller (with its mapping) to act as MSX joystick 1 or 2, without having to change the mapping. 
6. It must be possible to use a host controller to act as MSX JoyMega controller 1 or 2.


# Open items
* Should the mapping be specific for an MSX input device or generic?
  * I think specific, but that would mean different mapping combinations per host device per MSX device must be stored.
* Should we perhaps _not_ support a combination of host controller devices in a single mapping (as we do now)? I don't really see a use case to mix host controller + host keyboard events into a mapping for a single MSX device. This would allow to see the keyboard as a host controller device. But then: how to support the use case of 2 'keyjoysticks'? Just allow custom MSX keyboard class definitions?

# Design
* Store mapping of the combination of host controller type/class (make/model, not instance) and MSX controller type/class
* For a specific MSX pluggable instance (e.g. MSX joystick 1, MSX joystick 2, MSX JoyMega 1, MSX JoyMega 2), the user must be able to select a host controller instance which will be used for that device. The stored mapping for that instance (using the host device class to MSX device class mapping) is applied.
* 