### Message Types

* [ ] `0x04` [Register](Register) (Register with PBX system)
* [ ] `0x06` _Unknown_
* [ ] `0x08` [Register Decline](Register Decline)
* [ ] `0x20` [Stimulus](Stimulus) (Terminal control and terminal events)
* [ ] `0x28` [Alive-request](Alive-Request)
* [ ] `0x2a` [Alive-response](Alive-Response)
* [ ] `0x30` [Codec capabilities](Codec Capabilities)
* [ ] `0x31` [Payload control](Payload Control)

### Stimulus Messages

* [ ] `0x01` Keymodule (Sidecar) control
* [ ] `0x40` [Key control](Key Control) (Physical keys and LEDs)
* [X] `0x41` [Hookswitch off-hook](Hookswitch Off-Hook)
* [X] `0x42` [Hookswitch on-hook](Hookswitch On-Hook)
* [X] `0x43` [Set display](Set Display)
* [ ] `0x46` _Unknown_
* [X] `0x47` [Set contrast](Set Contrast)
* [ ] `0x48` _Unknown_
* [ ] `0x49` _Unknown_
* [X] `0x4a` [Set Clock](Set Clock)
* [ ] `0x4b` _Unknown_
* [ ] `0x4c` _Unknown_
* [ ] `0x4d` _Unknown_
* [ ] `0x53` _Unknown_
* [ ] `0x54` [Audio hardware control](Audio Hardware Control) (Earpiece, speaker, etc.)
* [X] `0x55` [Start Ringer](Start Ringer)
* [X] `0x56` [Stop Ringer](Stop Ringer)
* [X] `0x58` [Start tone-generation](Start Tone-Generation)
* [X] `0x59` [Stop tone-generation](Stop Tone-Generation)
* [X] `0x5b` [Set ringer volume](Set Ringer Volume)
* [ ] `0x5c` _Unknown_
* [X] `0x5e` [Create menu](Create Menu)
* [ ] `0x5f` _Unknown_
* [X] `0x60` [Part number](Part Number)
* [X] `0x6b` [Set FPK text](Set FPK Text)
* [X] `0x6e` [Switch FPK level](Switch FPK Level)
* [ ] `0x70` _Unknown_
* [ ] `0x71` _Unknown_
* [ ] `0x72` [Set menu item](Set Menu Item)
* [ ] `0x7d` _Unknown_
* [ ] `0x7e` _Unknown_

### Processes and Message Flows

* [X] [Initialization Phase](Initialization Phase)
* [ ] [Registration](Registration Process)