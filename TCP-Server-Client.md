# Overview

The jpize.net.tcp package contains classes that will make it easy to design and write a TCP server and client. 

Both sides work in _**non-blocking mode**_.



---
# Example

``` java
// create the server
TCPServer server = new TCPServer();
server.setOnConnect((connection) -> System.out.println("[Server] New connection"));
server.setOnDisconnect((connection, message) -> System.out.println("[Server] Lost connection: " + message));
server.setOnReceive((sender, bytes) -> {
    // receive 'ping' & send 'pong'
    System.out.println("[server]: received '" + new String(bytes) + "'");
    sender.send("pong".getBytes());
});
server.run(65000);

// create the client
TCPClient client = new TCPClient();
client.setOnConnect((connection) -> System.out.println("[Client] Connected"));
client.setOnDisconnect((connection, message) -> System.out.println("[Client] Disconnected: " + message));
client.setOnReceive((sender, bytes) -> {
    // reveive 'pong' & disconnecting
    System.out.println("[client]: received '" + new String(bytes) + "'");
    client.disconnect();
});
client.connect("localhost", 65000);

// send the 'ping' message & wait for client disconnection
client.send("ping".getBytes());
TimeUtils.waitFor(client::isClosed);
server.close();
```



---
# TCPConnection

The abstract class [TCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPConnection.java) contains following methods:

``` java
SocketChannel channel()
Socket socket()
SelectionKey selectionKey()
TCPSocketOptions options()

// sending byte array in different ways
boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)

// set cipher for receiving or sending data
void encodeOutput(Cipher encryptCipher)
void encodeInput(Cipher decryptCipher)
void encode(Cipher encryptCipher, Cipher decryptCipher)
void encode(AESKey encodeKey)

// user object attachment
void attach(Object attachment)
<O> O attachment()

int getPort()
int getLocalPort()
InetAddress getAddress()
InetAddress getLocalAddress()

boolean isConnected()
boolean isClosed()

void close()


static void registerFactory(Class<?> connectionClass, Factory factory)
static Factory getFactory(Class<?> connectionClass)
static Factory getFactory(TCPConnectionType type)
static TCPConnection create(Class<?> connectionClass, SocketChannel channel, SelectionKey selectionKey, TCPOptions options, TCPCloseable onClose)
```

Implementations:

| Class                                                                                                                                  | TCPConnectionType | Description                                              |
|----------------------------------------------------------------------------------------------------------------------------------------|-------------------|----------------------------------------------------------|
| [NativeTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/NativeTCPConnection.java) | NATIVE            | Implements standard data sending and receiving mechanism |
| [PacketTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/PacketTCPConnection.java) | PACKET            | Guaranteed to read all the array of sent bytes           | 

PACKET connection type is set by default.

---
# Interfaces

The [TCPListener](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListener.java) interface:
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Used to process received data.

---
The [TCPListenerStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListenerStream.java) interface:
``` java
void receive(TCPConnection sender, ExtDataInputStream stream)
```
Provides [ExtDataInputStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/io/ExtDataInputStream.java) instead of byte array for more convenient data reading.

---
The [TCPCloseable](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPCloseable.java) interface:
``` java
void close(TCPConnection connection, String message)
```

---
# TCPClient

The [TCPClient](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPClient.java) class contains following methods:

``` java
TCPConnection connection()

// the changed connection type will be applied when the next connect() method is called
TCPClient setConnectionType(Class<?> tcpConnectionClass)
TCPClient setConnectionType(TCPConnectionType type)

TCPClient setOnConnect(Consumer<TCPConnection> onConnect)
TCPClient setOnDisconnect(TCPCloseable onDisconnect)
TCPClient setOnReceive(TCPListener onReceive)
TCPClient setOnReceiveStream(TCPListenerStream onReceive)

TCPClient connect(SocketAddress socketAddress, long timeoutMillis)
TCPClient connect(SocketAddress socketAddress)
TCPClient connect(String host, int port, long timeoutMillis)
TCPClient connect(String host, int port)

boolean isConnected()
boolean isClosed()

TCPClient disconnect()

TCPClient encodeOutput(Cipher encryptCipher)
TCPClient encodeInput(Cipher decryptCipher)
TCPClient encode(Cipher encryptCipher, Cipher decryptCipher)
TCPClient encode(AESKey encodeKey)

boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)
```



---
# TCPServer

The [TCPServer](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPServer.java) class contains following methods:

``` java
TCPServer setConnectionType(Class<?> tcpConnectionClass)
TCPServer setConnectionType(TCPConnectionType type)

TCPServer setOnConnect(Consumer<TCPConnection> onConnect)
TCPServer setOnDisconnect(TCPCloseable onDisconnect)
TCPServer setOnReceive(TCPListener onReceive)
TCPServer setOnReceiveStream(TCPListenerStream onReceive)

TCPServer run(SocketAddress address)
TCPServer run(String host, int port)
TCPServer run(int port)

Collection<TCPConnection> getConnections()

boolean isRunning()
boolean isClosed()

TCPServer close()

// send to all connections
boolean broadcast(byte[] bytes)
boolean broadcast(DataStreamWriter streamWriter)
boolean broadcast(NetPacket<?> packet)
boolean broadcast(TCPConnection except, byte[] bytes)
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter)
boolean broadcast(TCPConnection except, NetPacket<?> packet)
```



---
# TCPSocketOptions

The [TCPSocketOptions](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPSocketOptions.java) class contains following methods:

``` java
Socket socket()

boolean getTcpNoDelay()
TCPOptions setTcpNoDelay(boolean on) // disable Nagle's algorithm (valid for client sockets)

int getSoLinger()
TCPOptions setSoLinger(boolean on, int linger) // linger on close if data is present

boolean getKeepAlive() 
TCPOptions setKeepAlive(boolean on) // turn on socket keepalive

int getSendBufferSize()
TCPOptions setSendBufferSize(int size) // set a hint the size of the underlying buffers for outgoing network I/O

int getReceiveBufferSize()
TCPOptions setReceiveBufferSize(int size) // set the size of the buffer actually used by the platform when receiving in data on this socket

int getTrafficClass()
TCPOptions setTrafficClass(int typeOfService) // low_cost (0x02) | reliability (0x04) | throughput (0x08) | low_delay (0x10)

boolean getReuseAddress()
TCPOptions setReuseAddress(boolean on) // enable reuse address for a socket

boolean getOOBInline()
TCPOptions setOOBInline(boolean on) // enable inline reception of TCP urgent data

String toString()
```