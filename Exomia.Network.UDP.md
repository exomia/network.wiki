# <code>UdpClientApm</code>

A UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.UDP.UdpClientApm
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientApm(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSend(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ReceiveAsync()<br /></dl>

___
# <code>UdpClientBase</code>

An UDP client base.
```csharp
public abstract class Exomia.Network.UDP.UdpClientBase
    : ClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientBase(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Fields

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>BigDataHandler<Int32></code> _bigDataHandler<br /></dl>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>UInt16</code> MaxPayloadSize<br /></dl>

___
## Methods

<details><summary><code>void</code> Configure()</summary><h3>Summary:</h3><p>Called after the <br />                method directly after the socket is successfully created.</p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)<br /></dl>

___
# <code>UdpClientEap</code>

A UDP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.UDP.UdpClientEap
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientEap(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSend(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ReceiveAsync()<br /></dl>

___
# <code>UdpServerApmBase<TServerClient></code>

A UDP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.UDP.UdpServerApmBase<TServerClient>
    : UdpServerBase<TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerApmBase`1(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> BeginSendTo(<code>EndPoint</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>

___
# <code>UdpServerBase<TServerClient></code>

An UDP server base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerBase`1(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Fields

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>BigDataHandler<ValueTuple<EndPoint, Int32>></code> _bigDataHandler<br /></dl>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>UInt16</code> MaxPayloadSize<br /></dl>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Configure()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)<br /></dl>

___
# <code>UdpServerClientBase</code>

An UDP server client base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerClientBase
    : ServerClientBase<EndPoint>, IServerClient

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UdpServerClientBase()<br /></dl>

___
## Properties

<details><summary><code>IPAddress</code> IPAddress</summary><h3>Summary:</h3><p>Gets the IP address.</p><hr /></details>

___
# <code>UdpServerEapBase<TServerClient></code>

A UDP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.UDP.UdpServerEapBase<TServerClient>
    : UdpServerBase<TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerEapBase`1(<code>UInt16</code> expectedMaxPayloadSize = 65484)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> BeginSendTo(<code>EndPoint</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> ListenAsync()<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnDispose(<code>Boolean</code> disposing)<br /></dl>

___
