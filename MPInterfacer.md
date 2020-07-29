# Overview

This is what is considered the "core" of this library.

This class serves as the "interface" between the 2 endpoints, although not directly.

Use this to:
* Send
* Receive
* Encrypt
* Retranslate

The packets you feed into it

***
## Initializing

The MPInterfacer class takes at least 5 arguments and the last one is the configuration.

Example: 
```cpp
uint8_t* ip_addr = { 192, 168, 11, 11 };
MPInterfacer* mpi = new MPInterfacer(1279346, 43629, ip_addr, false, "gamer123");
```

#### Arguments:
* `uint64_t ClientUUID` - As of version 0.6.6 it is unused, but it will serve as the Unique User ID of the client or server that you initialize.
* `uint16_t Port` - This is the port that the UDP listener is started on. This is also the default endpoint port used by the sendPacket() function.
* `uint8_t* address` - this is the **IPv4** address of the default endpoint used by the sendPacket() function.
* `bool isServer` - specifies whether the interfacer will be used as a server or not. If it is false, indicating that this is a client, it will call the HolePunch() function which uses the default IP address and port specified in prior arguments.
* `std::string pass` - this is the password that is used by the generatePrivateKey() function to generate a private key.
* `Configuration cfg` - this is an optional argument. More details below.


## Configuration
This is a struct that is fed into the MPInterfacer initializer to set different variables such as timings, retries, and reconnection attempts.

* `uint32_t ACKRetryCooldown` - This is the interval at which the ACKManager thread polls the ACK-able packet queue, it retirees sending the packets from this queue every `ACKRetryCooldown` **milliseconds**.
* `uint32_t ACKTimeoutTime` - this variable specifies after how many **milliseconds** to stop trying to resend the ACK-able packet from the internally managed queue.
* `uint32_t GameVersion` - specifies the game version where you are using this library. Can be whatever you want, changes nothing as of 0.6.6.
* `uint32_t SecurePrimeNumber` - specifies the prime number that is used in the Key Exchange process
* `std::string PublicStunServer` - specifies the default public stun server used for public IP resolution as well as the NAT type, and port mapping if relevant.
* `uint32_t ListenInterval` - specifies the interval at which the Listener thread is run, checking for available UDP packets and resolving them into a Packet class.
* `uint32_t ACKInterval` - specifies the interval at which the ACKManger thread is run, checking for timed-out packets.