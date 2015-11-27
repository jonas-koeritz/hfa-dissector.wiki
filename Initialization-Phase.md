The initialization phase consists of a timestamp exchange in order to start the registration with the server.

1. The client sends an Alive Request `0x28` message with a Timestamp Request `0x0f` attached to the server
2. The server responds with an empty Alive Response `0x2a`
3. The server sends an Alive Request with the current timestamp attached to the client
4. The client acknowledges the timestamp by repeating it in its following Alive Response
