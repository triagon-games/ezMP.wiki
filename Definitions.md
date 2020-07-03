### All of the definitions can be found in the `CommonDefinitions.h` file.

## Here is the list of definitions that the user is free to redefine and override within reason.

# General Definitions
* `__GAME_VER__` is the version of the game `default: 0`
* `SECURE_PRIME_NUMBER` is the prime number that is used during the key exchange `default: 0` **IT IS ABSOLUTELY MANDATORY TO CHANGE THIS FOR SECURITY REASONS**
* `ACK_TIMEOUT` is the timeout time in milliseconds of an ACK packet, after which the packet will no longer be resent again `default: 5000`
* `ACK_RETRY` is the time in milliseconds between packet send tries. A packet that has `isAwaitACK == true` will be resent every `ACK_RETRY` milliseconds `default: 5000`
* `PUBLIC_STUN_SERVER` is the public stun server that is used to obtain the NAT settings and port translation mode of the client `default: "stun.callwithus.com"`


# Packet Specific Definitions

**Packet Types:**

`LATENCY_PACKET: 0`

`ACK_RESPONSE: 255`

`HANDSHAKE_PACKET: 100`

`HIDDEN_PACKET: 101`

`SERVICE_PACKET: 102`

`UNSPECIFIED_PACKET: 0b11111111`