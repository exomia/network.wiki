# <code>TcpClientApm</code>

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientApm(<code>UInt16</code> maxPacketSize = 65508)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclientapm">Exomia.Network.TCP.TcpClientApm</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> BeginSendData(<code>Int32</code> packetID, <code>UInt32</code> commandID, <code>UInt32</code> responseID, <code>Byte*</code> src, <code>Int32</code> chunkLength, <code>Int32</code> chunkOffset, <code>Int32</code> length)<br /></dl>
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

<details><summary><code>.ctor</code> TcpClientBase(<code>UInt16</code> maxPacketSize)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclientbase">Exomia.Network.TCP.TcpClientBase</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>TcpClientEap</code>

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientEap(<code>UInt16</code> maxPacketSize = 65508)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclienteap">Exomia.Network.TCP.TcpClientEap</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> BeginSendData(<code>Int32</code> packetID, <code>UInt32</code> commandID, <code>UInt32</code> responseID, <code>Byte*</code> src, <code>Int32</code> chunkLength, <code>Int32</code> chunkOffset, <code>Int32</code> length)<br /></dl>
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

<details><summary><code>.ctor</code> TcpServerApmBase`1(<code>UInt16</code> maxPacketSize = 65508)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverapmbase`1">Exomia.Network.TCP.TcpServerApmBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>Int32</code> packetID, <code>UInt32</code> commandID, <code>UInt32</code> responseID, <code>Byte*</code> src, <code>Int32</code> chunkLength, <code>Int32</code> chunkOffset, <code>Int32</code> length)<br /></dl>

___
# <code>TcpServerBase<TServerClient></code>

A TCP server base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerBase`1(<code>UInt16</code> maxPacketSize)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverbase`1">Exomia.Network.TCP.TcpServerBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnAfterClientDisconnect(<code>TServerClient</code> client)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)<br /></dl>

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

<details><summary><code>.ctor</code> TcpServerEapBase`1(<code>UInt16</code> expectedMaxClients = 32, <code>UInt16</code> maxPacketSize = 65508)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="TcpServerEapBase&lt;TServerClient&gt;  "/&gt; class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - (Optional) The expected maximum clients.</li><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>Int32</code> packetID, <code>UInt32</code> commandID, <code>UInt32</code> responseID, <code>Byte*</code> src, <code>Int32</code> chunkLength, <code>Int32</code> chunkOffset, <code>Int32</code> length)<br /></dl>

___
