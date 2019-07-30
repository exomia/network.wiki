# <code>TcpClientApm</code>

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientApm(<code>UInt16</code> maxPacketSize = 65520)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclientapm">Exomia.Network.TCP.TcpClientApm</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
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
## Fields

<details><summary><code>UInt16</code> _maxPacketSize</summary><h3>Summary:</h3><p>Size of the maximum packet.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Receive(<code>CircularBuffer</code> circularBuffer, <code>Byte[]</code> bufferWrite, <code>Byte[]</code> bufferRead, <code>Int32</code> bytesTransferred)</summary><h3>Summary:</h3><p>Receives.</p><h3>Parameter:</h3><p><ul><li><code>circularBuffer</code> - Buffer for circular data.</li><li><code>bufferWrite</code> - The buffer write.</li><li><code>bufferRead</code> - The buffer read.</li><li><code>bytesTransferred</code> - The bytes transferred.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>TcpClientEap</code>

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : TcpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpClientEap(<code>UInt16</code> maxPacketSize = 65520)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpclienteap">Exomia.Network.TCP.TcpClientEap</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>TcpServerApmBase<TServerClient></code>

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : TcpServerBase<TServerClient>, IServer<Socket, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerApmBase`1(<code>UInt16</code> maxPacketSize = 65520)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverapmbase`1">Exomia.Network.TCP.TcpServerApmBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
# <code>TcpServerBase<TServerClient></code>

A TCP server base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerBase`1(<code>UInt16</code> maxPacketSize)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverbase`1">Exomia.Network.TCP.TcpServerBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - Size of the maximum packet.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>UInt16</code> _maxPacketSize</summary><h3>Summary:</h3><p>Size of the maximum packet.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnAfterClientDisconnect(<code>TServerClient</code> client)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)<br /></dl>
<details><summary><code>void</code> Receive(<code>Socket</code> socket, <code>CircularBuffer</code> circularBuffer, <code>Byte[]</code> bufferWrite, <code>Byte[]</code> bufferRead, <code>Int32</code> bytesTransferred)</summary><h3>Summary:</h3><p>Receives.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - The socket.</li><li><code>circularBuffer</code> - Buffer for circular data.</li><li><code>bufferWrite</code> - The buffer write.</li><li><code>bufferRead</code> - The buffer read.</li><li><code>bytesTransferred</code> - The bytes transferred.</li></ul></p><hr /></details>

___
# <code>TcpServerClientBase</code>

A TCP server client base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerClientBase
    : ServerClientBase<Socket>

```

## Constructors

<details><summary><code>.ctor</code> TcpServerClientBase(<code>Socket</code> socket)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.TCP#tcpserverclientbase">Exomia.Network.TCP.TcpServerClientBase</a> class.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - The socket.</li></ul></p><hr /></details>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IPAddress</code> IPAddress<br /></dl>

___
# <code>TcpServerEapBase<TServerClient></code>

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : TcpServerBase<TServerClient>, IServer<Socket, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> TcpServerEapBase`1(<code>UInt16</code> expectedMaxClients = 32, <code>UInt16</code> maxPacketSize = 65520)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="TcpServerEapBase&lt;TServerClient&gt;  "/&gt; class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - (Optional) The expected maximum clients.</li><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
