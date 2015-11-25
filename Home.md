### Message Types

* [ ] `0x04` Register (Register with PBX system)
* [ ] `0x06` _Unknown_
* [ ] `0x08` Register Decline
* [ ] `0x20` Stimulus (Terminal control and terminal events)
* [ ] `0x28` Alive-request
* [ ] `0x2a` Alive-response
* [ ] `0x30` _Unknown_ (Codec Setup?)
* [ ] `0x31` Payload control

### Stimulus Messages

* [ ] `0x01` Keymodule (Sidecar) control
* [ ] `0x40` Key control (Physical keys and LEDs)
* [X] `0x41` Hookswitch off-hook
* [X] `0x42` Hookswitch on-hook
* [X] `0x43` Set display
* [ ] `0x46` _Unknown_
* [X] `0x47` Set contrast
* [ ] `0x48` _Unknown_
* [ ] `0x49` _Unknown_
* [ ] `0x4a` _Unknown_
* [ ] `0x4b` _Unknown_
* [ ] `0x4c` _Unknown_
* [ ] `0x4d` _Unknown_
* [ ] `0x53` _Unknown_
* [ ] `0x54` Audio hardware control (Earpiece, speaker, etc.)
* [X] `0x58` Start tone-generation
* [X] `0x59` Stop tone-generation
* [X] `0x5b` Set ringer volume
* [ ] `0x5c` _Unknown_
* [X] `0x5e` Create menu
* [ ] `0x5f` _Unknown_
* [X] `0x60` Part number
* [X] `0x6b` Set FPK text
* [X] `0x6e` Switch FPK level
* [ ] `0x70` _Unknown_
* [ ] `0x71` _Unknown_
* [ ] `0x72` Set menu item
* [ ] `0x7d` _Unknown_
* [ ] `0x7e` _Unknown_