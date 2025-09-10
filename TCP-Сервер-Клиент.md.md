
# Пример
1) Клиент отсылает сообщение «*ping*» серверу.
2) Сервер получает «*ping*» и отсылает «*pong*» клиенту.
3) Клиент получает «*pong*» и закрывает соединение.

``` java
// создаем сервер
TCPServer server = new TCPServer();
server.setOnConnect((connection) -> System.out.println("[Server] New connection"));
server.setOnDisconnect((connection, message) -> System.out.println("[Server] Lost connection: " + message));
server.setOnReceive((sender, bytes) -> {
    // 2) получаем 'ping' и сразу отправляем 'pong'
    System.out.println("[Server] Received '" + new String(bytes) + "'");
    sender.send("pong".getBytes());
});
server.run(65000);

// создаем клиент
TCPClient client = new TCPClient();
client.setOnConnect((connection) -> System.out.println("[Сlient] Connected"));
client.setOnDisconnect((connection, message) -> System.out.println("[Сlient] Disconnected: " + message));
client.setOnReceive((sender, bytes) -> {
    // 3) принимаем 'pong' и закрываем соединение
    System.out.println("[Client] Received '" + new String(bytes) + "'");
    client.disconnect();
});
client.connect("localhost", 65000);

// 1) отправляем сообщение 'ping' 
client.send("ping".getBytes());

// ждем отключения клиента
while(!client.isClosed())
	Thread.onSpinWait();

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

String toString() // то же, что и getName()
String getName()
void setName(String name)

// ассоциирование с пользовательским объектом
<O> O attachment()
void attach(Object attachment)

void encryptOutput(Cipher encryptCipher)
void encryptInput(Cipher decryptCipher)
void encrypt(Cipher encryptCipher, Cipher decryptCipher)

boolean send(byte[] bytes)
boolean send(BinaryStreamWriter streamWriter) // если установлена библиотека ResourceFlow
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

Реализации:

| Класс                                                                                                                                             | TCPConnectionType | Описание                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| [NativeTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/NativeTCPConnection.java) | **NATIVE**        | Не добавляются дополнительные данные. <br>Сообщение может быть прочитано по частям.                                  |
| [PacketTCPConnection](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/PacketTCPConnection.java) | **PACKET**        | Полностью читает данные отправленные другой стороной.<br>При отправке добавляется размер данных для цельного чтения. |

В новых объектах TCPServer и TCPClient по умолчанию установлен тип соединения **PACKET**.

---
# Интерфейсы

Интерфейс [TCPReceiver](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPReceiver.java):
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Вызывается для обработки полученных данных.

---
*Если установлена библиотека ResourceFlow.*
Интерфейс [TCPReceiverStream](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPReceiverStream.java):
``` java
void receive(TCPConnection sender, BinaryInputStream stream)
```
Предоставляет [BinaryInputStream](https://github.com/generaloss/resource-flow/tree/master/src/main/java/generaloss/resourceflow/stream/BinaryInputStream.java) вместо массива для более удобного считывания данных.

---
Интерфейс [TCPCloseable](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPCloseable.java):
``` java
void close(TCPConnection connection, String message)
```

---
Интерфейс [TCPErrorHandler](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPErrorHandler.java):
``` java
void error(TCPConnection connection, String source, Exception exception)
```
Используется для обработки пользовательских ошибок.

---
# TCPClient

Класс [TCPClient](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPClient.java) содержит следующие методы:

``` java
TCPConnection connection()

// установленный тип подключения применится при следующем вызове connect()
TCPClient setConnectionType(Class<?> tcpConnectionClass)
TCPClient setConnectionType(TCPConnectionType connectionType)

TCPClient setOnConnect(Consumer<TCPConnection> onConnect)
TCPClient setOnDisconnect(TCPCloseable onDisconnect)
TCPClient setOnReceive(TCPReceiver onReceive)
TCPClient setOnReceiveStream(TCPReceiverStream onReceive) // если установлена библиотека ResourceFlow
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
boolean send(BinaryStreamWriter streamWriter) // если установлена библиотека ResourceFlow
boolean send(NetPacket<?> packet)
```

---
# TCPServer

Класс [TCPServer](https://github.com/generaloss/network-forge/tree/master/src/main/java/generaloss/networkforge/tcp/TCPServer.java) содержит следующие методы:

``` java
TCPServer setConnectionType(Class<?> tcpConnectionClass)
TCPServer setConnectionType(TCPConnectionType connectionType)

TCPServer setOnConnect(Consumer<TCPConnection> onConnect)
TCPServer setOnDisconnect(TCPCloseable onDisconnect)
TCPServer setOnReceive(TCPReceiver onReceive)
TCPServer setOnReceiveStream(TCPReceiverStream onReceive) // если установлена библиотека ResourceFlow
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
boolean broadcast(DataStreamWriter streamWriter) // если установлена библиотека ResourceFlow
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter) // если установлена библиотека ResourceFlow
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