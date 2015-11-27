Alive messages are sent like like an ICMP echo between client and server. Most of the time the client initiates the dialog.
The alive request may contain items in TLV (Type Length Value) format. The only observed item type is `0x0f`.

An item of type `0x0f` with length `0` is a "Timestamp Request" message. The response to the timestamp request will not be sent inside the Alive-response. The server will initiate a Alive-Request on its own to provide the client with a valid timestamp. These process represents the first stage of the initialization phase.