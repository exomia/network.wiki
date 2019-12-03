# <code>TcpClientApm</code>

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientApm(<code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclientapm">Exomia.Network.TCP.TcpClientApm</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>TcpClientBase</code>

A TCP client base.
```csharp
public abstract class Exomia.Network.TCP.TcpClientBase
    : ClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientBase(<code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverbase`1">Exomia.Network.TCP.TcpServerBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>Byte[]</code> _bufferRead</summary><h3>Summary:</h3><p>The buffer read.</p><hr /></details>
<details><summary><code>CircularBuffer</code> _circularBuffer</summary><h3>Summary:</h3><p>Buffer for circular data.</p><hr /></details>
<details><summary><code>UInt16</code> _payloadSize</summary><h3>Summary:</h3><p>Size of the payload.</p><hr /></details>

___
## Properties

<details><summary><code>UInt16</code> MaxPayloadSize</summary><h3>Summary:</h3><p>Gets the maximum size of the payload.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Configure()</summary><h3>Summary:</h3><p>Called after the <a href="Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System#int32)">Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System.Int32)</a> method directly after the socket is successfully created.</p><hr /></details>
<details><summary><code>void</code> Receive(<code>Byte[]</code> buffer, <code>Int32</code> bytesTransferred)</summary><h3>Summary:</h3><p>Receives.</p><h3>Parameter:</h3><p><ul><li><code>buffer</code> - The buffer.</li><li><code>bytesTransferred</code> - The bytes transferred.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>TcpClientEap</code>

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientEap(<code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclienteap">Exomia.Network.TCP.TcpClientEap</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>TcpServerApmBase<TServerClient></code>

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : TcpServerBase<TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerApmBase`1(<code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverapmbase`1">Exomia.Network.TCP.TcpServerApmBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>

___
# <code>TcpServerBase<TServerClient></code>

A TCP server base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerBase`1(<code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverbase`1">Exomia.Network.TCP.TcpServerBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>UInt16</code> _payloadSize</summary><h3>Summary:</h3><p>Size of the payload.</p><hr /></details>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>UInt16</code> MaxPayloadSize<br /></dl>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Configure()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnAfterClientDisconnect(<code>TServerClient</code> client)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)<br /></dl>
<details><summary><code>void</code> Receive(<code>Socket</code> socket, <code>Byte[]</code> buffer, <code>Int32</code> bytesTransferred, <code>ServerClientStateObject<TServerClient></code> state)</summary><h3>Summary:</h3><p>Receives.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - The socket.</li><li><code>buffer</code> - The buffer.</li><li><code>bytesTransferred</code> - The bytes transferred.</li><li><code>state</code> - The state.</li></ul></p><hr /></details>

___
# <code>TcpServerClientBase</code>

A TCP server client base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerClientBase
    : ServerClientBase<Socket>, IServerClient

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpServerClientBase()<br /></dl>

___
## Properties

<details><summary><code>IPAddress</code> IPAddress</summary><h3>Summary:</h3><p>Gets the IP address.</p><hr /></details>

___
# <code>TcpServerEapBase<TServerClient></code>

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : TcpServerBase<TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerEapBase`1(<code>UInt16</code> expectedMaxClients = 32, <code>UInt16</code> expectedMaxPayloadSize = 57318)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpservereapbase`1">Exomia.Network.TCP.TcpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - (Optional) The expected maximum clients.</li><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>

___
