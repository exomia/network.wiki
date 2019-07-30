# <code>UdpClientApm</code>

A UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.UDP.UdpClientApm
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientApm(<code>UInt16</code> maxPacketSize = 65522)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpclientapm">Exomia.Network.UDP.UdpClientApm</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>UdpClientBase</code>

An UDP client base.
```csharp
public abstract class Exomia.Network.UDP.UdpClientBase
    : ClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientBase(<code>UInt16</code> maxPacketSize)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpclientbase">Exomia.Network.UDP.UdpClientBase</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - Size of the maximum packet.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>UInt16</code> _maxPacketSize</summary><h3>Summary:</h3><p>Size of the maximum packet.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Receive(<code>Byte[]</code> buffer, <code>Int32</code> bytesTransferred)<br /></dl>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>UdpClientEap</code>

A UDP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.UDP.UdpClientEap
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientEap(<code>UInt16</code> maxPacketSize = 65522)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpclienteap">Exomia.Network.UDP.UdpClientEap</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - command id.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>UdpServerApmBase<TServerClient></code>

A UDP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.UDP.UdpServerApmBase<TServerClient>
    : UdpServerBase<TServerClient>, IServer<EndPoint, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerApmBase`1(<code>UInt16</code> expectedMaxClients, <code>UInt16</code> maxPacketSize = 65522)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpserverapmbase`1">Exomia.Network.UDP.UdpServerApmBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - The expected maximum clients.</li><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
# <code>UdpServerBase<TServerClient></code>

An UDP server base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<EndPoint, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerBase`1(<code>UInt16</code> maxPacketSize)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpservereapbase`1">Exomia.Network.UDP.UdpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>maxPacketSize</code> - Size of the maximum packet.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>UInt16</code> _maxPacketSize</summary><h3>Summary:</h3><p>Size of the maximum packet.</p><hr /></details>

___
## Methods

<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<details><summary><code>void</code> Receive(<code>Byte[]</code> buffer, <code>Int32</code> bytesTransferred, <code>EndPoint</code> ep)</summary><h3>Summary:</h3><p>Receives.</p><h3>Parameter:</h3><p><ul><li><code>buffer</code> - The buffer.</li><li><code>bytesTransferred</code> - The bytes transferred.</li><li><code>ep</code> - The ep.</li></ul></p><hr /></details>

___
# <code>UdpServerClientBase</code>

An UDP server client base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerClientBase
    : ServerClientBase<EndPoint>

```

## Constructors

<details><summary><code>.ctor</code> UdpServerClientBase(<code>EndPoint</code> endPoint)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpserverclientbase">Exomia.Network.UDP.UdpServerClientBase</a> class.</p><h3>Parameter:</h3><p><ul><li><code>endPoint</code> - The end point.</li></ul></p><hr /></details>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>IPAddress</code> IPAddress<br /></dl>

___
# <code>UdpServerEapBase<TServerClient></code>

A UDP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.UDP.UdpServerEapBase<TServerClient>
    : UdpServerBase<TServerClient>, IServer<EndPoint, TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerEapBase`1(<code>UInt16</code> expectedMaxClients, <code>UInt16</code> maxPacketSize = 65522)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpservereapbase`1">Exomia.Network.UDP.UdpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - The expected maximum clients.</li><li><code>maxPacketSize</code> - (Optional) Size of the maximum packet.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnDispose(<code>Boolean</code> disposing)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>

___
