
# Example
1) The client sends a «*ping*» message to the server.
2) The server receives «*ping*» and sends «*pong*» to the client.
3) The client receives «*ping*» and closes the connection.

``` java
// create the server
TCPServer server = new TCPServer();
server.setOnConnect((connection) -> System.out.println("[Server] New connection"));
server.setOnDisconnect((connection, message) -> System.out.println("[Server] Lost connection: " + message));
server.setOnReceive((sender, bytes) -> {
    // 2) receive «ping» and then send «pong»
    System.out.println("[Server] Received '" + new String(bytes) + "'");
    sender.send("pong".getBytes());
});
server.run(65000);

// create the client
TCPClient client = new TCPClient();
client.setOnConnect((connection) -> System.out.println("[Сlient] Connected"));
client.setOnDisconnect((connection, message) -> System.out.println("[Сlient] Disconnected: " + message));
client.setOnReceive((sender, bytes) -> {
    // 3) receive «pong» and close the connection
    System.out.println("[Client] Received '" + new String(bytes) + "'");
    client.disconnect();
});
client.connect("localhost", 65000);

// 1) send «ping» message 
client.send("ping".getBytes());

// wait for client disconnection
while(!client.isClosed())
	Thread.onSpinWait();

server.close();
```

---
# TCPConnection

The abstract class [TCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPConnection.java) contains following methods:

``` java
SocketChannel channel()
Socket socket()
SelectionKey selectionKey()
TCPSocketOptions options()

String toString() // same as getName()
String getName()
void setName(String name)

// association with a user object
<O> O attachment()
void attach(Object attachment)

void encryptOutput(Cipher encryptCipher)
void encryptInput(Cipher decryptCipher)
void encrypt(Cipher encryptCipher, Cipher decryptCipher)

boolean send(byte[] bytes)
boolean send(BinaryStreamWriter streamWriter) // if the ResourceFlow library is installed
boolean send(NetPacket<?> packet)

int getSendQueueSize()

void close()
boolean isConnected()
boolean isClosed()

int getPort()
int getLocalPort()
InetAddress getAddress()
InetAddress getLocalAddress()


static void registerFactory(Class<?> connectionClass, Factory factory)
static Factory getFactory(Class<?> connectionClass)
static Factory getFactory(TCPConnectionType connectionType)
static TCPConnection create(Class<?> connectionClass, SocketChannel channel, SelectionKey selectionKey, TCPOptions options, TCPCloseable onClose)
```

Implementations:

| Class                                                                                                                                             | TCPConnectionType | Description                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------- |
| [NativeTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/NativeTCPConnection.java) | **NATIVE**        | No additional data is added. <br>The message can be read in parts.                                        |
| [PacketTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/PacketTCPConnection.java) | **PACKET**        | Fully reads data sent by the other side.<br>When sending, the size of the data is added for full reading. |

The new TCPServer and TCPClient objects have the default connection type set to **PACKET**.

---
# Interfaces

The [TCPReceiver](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPReceiver.java) interface:
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Called to process the received data.

---
*If the ResourceFlow library is installed.*
The [TCPReceiverStream](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPReceiverStream.java) interface:
``` java
void receive(TCPConnection sender, BinaryInputStream stream)
```
Provides a [BinaryInputStream](https://github.com/generaloss/resource-flow/tree/master/src/main/java/generaloss/resourceflow/stream/BinaryInputStream.java) instead of an array for easier data reading.

---
The [TCPCloseable](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPCloseable.java) interface:
``` java
void close(TCPConnection connection, String message)
```

---
The [TCPErrorHandler](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPErrorHandler.java) interface:
``` java
void error(TCPConnection connection, String source, Exception exception)
```
Used to handle user errors.

---
# TCPClient

The [TCPClient](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPClient.java) contains following methods:

``` java
TCPConnection connection()

// the set connection type will be applied in the next connect() call
TCPClient setConnectionType(Class<?> tcpConnectionClass)
TCPClient setConnectionType(TCPConnectionType connectionType)

TCPClient setOnConnect(Consumer<TCPConnection> onConnect)
TCPClient setOnDisconnect(TCPCloseable onDisconnect)
TCPClient setOnReceive(TCPReceiver onReceive)
TCPClient setOnReceiveStream(TCPReceiverStream onReceive) // if the ResourceFlow library is installed
TCPClient setOnError(TCPErrorHandler onError)

TCPClient connect(SocketAddress socketAddress, long timeoutMillis)
TCPClient connect(SocketAddress socketAddress)
TCPClient connect(String host, int port, long timeoutMillis)
TCPClient connect(String host, int port)

boolean isConnected()
boolean isClosed()

TCPClient disconnect()

TCPClient encryptOutput(Cipher encryptCipher)
TCPClient encryptInput(Cipher decryptCipher)
TCPClient encrypt(Cipher encryptCipher, Cipher decryptCipher)

boolean send(byte[] bytes)
boolean send(BinaryStreamWriter streamWriter) // if the ResourceFlow library is installed
boolean send(NetPacket<?> packet)
```

---
# TCPServer

The [TCPServer](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPServer.java) contains following methods:

``` java
TCPServer setConnectionType(Class<?> tcpConnectionClass)
TCPServer setConnectionType(TCPConnectionType connectionType)

TCPServer setOnConnect(Consumer<TCPConnection> onConnect)
TCPServer setOnDisconnect(TCPCloseable onDisconnect)
TCPServer setOnReceive(TCPReceiver onReceive)
TCPServer setOnReceiveStream(TCPReceiverStream onReceive) // if the ResourceFlow library is installed
TCPServer setOnError(TCPErrorHandler onError)

TCPServer run(InetAddress address, int... ports)
TCPServer run(String hostname, int... ports)
TCPServer run(int... ports)

Collection<TCPConnection> getConnections()

boolean isRunning()
boolean isClosed()

TCPServer close()

boolean broadcast(byte[] bytes)
boolean broadcast(TCPConnection except, byte[] bytes)
boolean broadcast(NetPacket<?> packet)
boolean broadcast(TCPConnection except, NetPacket<?> packet)
boolean broadcast(DataStreamWriter streamWriter) // if the ResourceFlow library is installed
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter) // if the ResourceFlow library is installed
```

---
# TCPSocketOptions

The [TCPSocketOptions](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPSocketOptions.java) contains following methods:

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