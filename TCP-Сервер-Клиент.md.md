# Обзор

Клиент и сервер работают в _**неблокирующем режиме**_.



---
# Пример

``` java
// создаем сервер
TCPServer server = new TCPServer();
server.setOnConnect((connection) -> System.out.println("[Server] New connection"));
server.setOnDisconnect((connection, message) -> System.out.println("[Server] Lost connection: " + message));
server.setOnReceive((sender, bytes) -> {
    // принимаем 'ping' и отсылаем 'pong'
    System.out.println("[server]: received '" + new String(bytes) + "'");
    sender.send("pong".getBytes());
});
server.run(65000);

// создаем клиент
TCPClient client = new TCPClient();
client.setOnConnect((connection) -> System.out.println("[Сlient] Connected"));
client.setOnDisconnect((connection, message) -> System.out.println("[Сlient] Disconnected: " + message));
client.setOnReceive((sender, bytes) -> {
    // принимаем 'pong' и отключаемся
    System.out.println("[client]: received '" + new String(bytes) + "'");
    client.disconnect();
});
client.connect("localhost", 65000);

// отсылаем сообщение 'ping' и ждем отключения клиента
client.send("ping".getBytes());
TimeUtils.waitFor(client::isClosed);
server.close();
```



---
# TCPConnection

Абстрактный класс [TCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPConnection.java) содержит следующие методы:

``` java
SocketChannel channel()
Socket socket()
SelectionKey selectionKey()
TCPSocketOptions options()

// отправка массива байтов разными способами
boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)

// установка криптографа для получения или отправки данных
void encodeOutput(Cipher encryptCipher)
void encodeInput(Cipher decryptCipher)
void encode(Cipher encryptCipher, Cipher decryptCipher)
void encode(AESKey encodeKey)

// прикрипление пользовательского объекта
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

Реализации:

| Класс                                                                                                                                  | TCPConnectionType | Описание                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------|-------------------|------------------------------------------------------------|
| [NativeTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/NativeTCPConnection.java) | NATIVE            | Реализует стандартный механизм отправки и получения данных |
| [PacketTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/PacketTCPConnection.java) | PACKET            | Гарантированно читает весь массив отправленных байтов      | 

По умолчанию установлен тип соединения PACKET.

---
# Интерфейсы

Интерфейс [TCPListener](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPListener.java):
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Служит для обработки полученных данных.

---
Интерфейс [TCPListenerStream](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPListenerStream.java):
``` java
void receive(TCPConnection sender, ExtDataInputStream stream)
```
Предоставляет [ExtDataInputStream](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/io/ExtDataInputStream.java) вместо массива для более удобного считывания данных.

---
Интерфейс [TCPCloseable](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPCloseable.java):
``` java
void close(TCPConnection connection, String message)
```

---
# TCPClient

Класс [TCPClient](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPClient.java) содержит следующие методы:

``` java
TCPConnection connection()

// измененный тип подключения применится при следующем вызове метода connect()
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

Класс [TCPServer](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPServer.java) содержит следующие методы:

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

// отправить данные всем подключениям
boolean broadcast(byte[] bytes)
boolean broadcast(DataStreamWriter streamWriter)
boolean broadcast(NetPacket<?> packet)
boolean broadcast(TCPConnection except, byte[] bytes)
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter)
boolean broadcast(TCPConnection except, NetPacket<?> packet)
```



---
# TCPSocketOptions

Класс [TCPSocketOptions](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPSocketOptions.java) содержит следующие методы:

``` java
Socket socket()

boolean getTcpNoDelay()
TCPOptions setTcpNoDelay(boolean on) // отключить алгоритм Нагла (только для клиентских сокетов)

int getSoLinger()
TCPOptions setSoLinger(boolean on, int linger) // задержать закрытие сокета, если присутствуют данные 

boolean getKeepAlive() 
TCPOptions setKeepAlive(boolean on) // включите функцию поддержки соединения для сокетов

int getSendBufferSize()
TCPOptions setSendBufferSize(int size) // задать ориентир размера базовых буферов для исходящего сетевого ввода/вывода

int getReceiveBufferSize()
TCPOptions setReceiveBufferSize(int size) // задать размер буфера, фактически используемого платформой при приеме данных на этот сокет

int getTrafficClass()
TCPOptions setTrafficClass(int typeOfService) // малая_стоимость (0x02) | надежность (0x04) | пропускная_способность (0x08) | низкая_задержка (0x10)

boolean getReuseAddress()
TCPOptions setReuseAddress(boolean on) // включить повторное использование адреса для сокета

boolean getOOBInline()
TCPOptions setOOBInline(boolean on) // включение поточного приема срочных данных TCP

String toString()
```