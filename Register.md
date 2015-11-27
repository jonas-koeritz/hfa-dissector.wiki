The register message sent by a HFA client to the server contains various information elements.
The elements are encoded in a TLV (Type Length Value) based structure.

These types have been observed:

* `0x01` Device IP-Address
* `0x09` Unknown (Length: 1, Typical Value: 0x06)
* `0x0e` Registration Data (Contains a timestamp, password hash and the clients software version)
* `0x28` Unknown (Length: 1, Typical Value: 0x01)
* `0x72` Subscriber Number (Contains a Type of Number identifier and the subscriber number)
* `0x79` Unknown (Length: 0)
* `0x7a` Unknown (Length: 0)
* `0x7b` Unknown (Length: 1, Typical Value: 0x00)
* `0x7f` MAC-Address (Contains the 6-Byte MAC-Address of the client, seems to be optional)

The exact structure of the Registration Data `0x0e` message is unknown. The timestamp inside the registration data matches the timestamp sent from the server to the client during the initialization phase (Before registration). The timestamp will match, even when time has passed since the initialization phase. The password hash will change with every registration. This indicates that the password hashing function incorporates the timestamp sent by the server like in a challange response system.