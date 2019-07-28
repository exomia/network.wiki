# <code>UdpClientApm</code>

A UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.UDP.UdpClientApm
    : ClientBase, IClient, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpClientApm(<code>UInt16</code> maxPacketSize = 65522)<br /></dl>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>UdpClientEap</code>

A UDP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.UDP.UdpClientEap
    : ClientBase, IClient, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpClientEap(<code>Int32</code> maxPacketSize = 65522)<br /></dl>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>UdpServerApmBase<TServerClient></code>

A UDP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.UDP.UdpServerApmBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<EndPoint, TServerClient>, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpServerApmBase`1(<code>UInt32</code> maxClients, <code>Int32</code> maxPacketSize = 65522)<br /></dl>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
# <code>UdpServerClientBase</code>

An UDP server client base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerClientBase
    : ServerClientBase<EndPoint>

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpServerClientBase(<code>EndPoint</code> endPoint)<br /></dl>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IPAddress</code> IPAddress<br /></dl>

___
# <code>UdpServerEapBase<TServerClient></code>

A UDP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.UDP.UdpServerEapBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<EndPoint, TServerClient>, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpServerEapBase`1(<code>UInt32</code> maxClients, <code>Int32</code> maxPacketSize = 65522)<br /></dl>

___
## Fields

<details><summary><code>Int32</code> _maxPacketSize</summary><h3>Summary:</h3><p>Size of the maximum packet.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnDispose(<code>Boolean</code> disposing)<br /></dl>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
