# <code>TcpClientApm</code>

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : ClientBase, IClient, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpClientApm(<code>UInt16</code> maxPacketSize = 65520)<br /></dl>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>TcpClientEap</code>

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : ClientBase, IClient, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpClientEap(<code>UInt16</code> maxPacketSize = 65520)<br /></dl>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>TcpServerApmBase<TServerClient></code>

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket, TServerClient>, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpServerApmBase`1(<code>Int32</code> maxPacketSize = 65520)<br /></dl>

___
## Fields

<details><summary><code>Int32</code> _maxPacketSize</summary><h3>Summary:</h3><p>_maxPacketSize.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnAfterClientDisconnect(<code>Socket</code> arg0)<br /></dl>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
# <code>TcpServerClientBase</code>

A TCP server client base.
```csharp
public abstract class Exomia.Network.TCP.TcpServerClientBase
    : ServerClientBase<Socket>

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpServerClientBase(<code>Socket</code> socket)<br /></dl>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IPAddress</code> IPAddress<br /></dl>

___
# <code>TcpServerEapBase<TServerClient></code>

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket, TServerClient>, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> TcpServerEapBase`1(<code>UInt32</code> expectedMaxClient = 32, <code>Int32</code> maxPacketSize = 65520)<br /></dl>

___
## Fields

<details><summary><code>Int32</code> _maxPacketSize</summary><h3>Summary:</h3><p>_maxPacketSize.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnAfterClientDisconnect(<code>Socket</code> arg0)<br /></dl>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>Socket</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
