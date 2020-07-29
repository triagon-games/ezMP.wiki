### All of the definitions can be found in the `CommonDefinitions.h` file.

# Packet Specific Definitions

**Packet Types:**

| Definition           | Value      |
|----------------------|------------|
| LATENCY_PACKET       | 0          |
| LOGIN_PACKET         | 1          |
| NETWORK_TABLE_PACKET | 11         |
| ACK_RESPONSE         | 255        |
| HANDSHAKE_PACKET     | 100        |
| HIDDEN_PACKET        | 101        |
| SERVICE_PACKET       | 102        |
| UNSPECIFIED_PACKET   | 0b11111111 |

**Packet Variables:**

| Definition           | Value |
|----------------------|-------|
| PACKET_FLOAT         | 1     |
| PACKET_DOUBLE        | 2     |
| PACKET_BYTE          | 3     |
| PACKET_U16           | 4     |
| PACKET_U32           | 5     |
| PACKET_U64           | 6     |
| PACKET_STRING        | 7     |
| PACKET_VARIABLE_NAME | 200   |
| PACKET_ENUMERATOR    | 201   |

`PACKET_VARIABLE_NAME` and `PACKET_ENUMERATOR` are internal definitions and should not be used by the user. They are only used in the NTPacket wrapper for the Packet class.