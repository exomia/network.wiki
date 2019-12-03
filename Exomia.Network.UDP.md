# <code>UdpClientApm</code>

A UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.UDP.UdpClientApm
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientApm(<code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpclientapm">Exomia.Network.UDP.UdpClientApm</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>UdpClientBase</code>

An UDP client base.
```csharp
public abstract class Exomia.Network.UDP.UdpClientBase
    : ClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientBase(<code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpservereapbase`1">Exomia.Network.UDP.UdpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>UInt16</code> MaxPayloadSize</summary><h3>Summary:</h3><p>Gets the maximum size of the payload.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Configure()</summary><h3>Summary:</h3><p>Called after the <a href="Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System#int32)">Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System.Int32)</a> method directly after the socket is successfully created.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
# <code>UdpClientEap</code>

A UDP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.UDP.UdpClientEap
    : UdpClientBase, IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpClientEap(<code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpclienteap">Exomia.Network.UDP.UdpClientEap</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>SendError</code> BeginSendData(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>

___
# <code>UdpServerApmBase<TServerClient></code>

A UDP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.UDP.UdpServerApmBase<TServerClient>
    : UdpServerBase<TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerApmBase`1(<code>UInt16</code> expectedMaxClients, <code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpserverapmbase`1">Exomia.Network.UDP.UdpServerApmBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - The expected maximum clients.</li><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>

___
# <code>UdpServerBase<TServerClient></code>

An UDP server base.
```csharp
public abstract class Exomia.Network.UDP.UdpServerBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> UdpServerBase`1(<code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpservereapbase`1">Exomia.Network.UDP.UdpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Properties

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>UInt16</code> MaxPayloadSize<br /></dl>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Configure()<br /></dl>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>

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

<details><summary><code>.ctor</code> UdpServerEapBase`1(<code>UInt16</code> expectedMaxClients, <code>UInt16</code> expectedMaxPayloadSize = 65482)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network.UDP#udpservereapbase`1">Exomia.Network.UDP.UdpServerEapBase`1</a> class.</p><h3>Parameter:</h3><p><ul><li><code>expectedMaxClients</code> - The expected maximum clients.</li><li><code>expectedMaxPayloadSize</code> - (Optional) Size of the expected maximum payload.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> OnDispose(<code>Boolean</code> disposing)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>EndPoint</code> arg0, <code>PacketInfo&</code> packetInfo)<br /></dl>

___
