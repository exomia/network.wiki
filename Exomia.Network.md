# <code>ClientBase</code>

A TCP/UDP-Client base.
```csharp
public abstract class Exomia.Network.ClientBase
    : IClient, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ClientBase(<code>Byte</code> listenerCount = 1)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network#clientbase">Exomia.Network.ClientBase</a> class.</p><h3>Parameter:</h3><p><ul><li><code>listenerCount</code> - (Optional) The listener count.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>BigDataHandler</code> _bigDataHandler</summary><h3>Summary:</h3><p>The big data handler.</p><hr /></details>
<details><summary><code>Socket</code> _clientSocket</summary><h3>Summary:</h3><p>The client socket.</p><hr /></details>
<details><summary><code>CompressionMode</code> _compressionMode</summary><h3>Summary:</h3><p>The compression mode.</p><hr /></details>
<details><summary><code>EncryptionMode</code> _encryptionMode</summary><h3>Summary:</h3><p>The encryption mode.</p><hr /></details>
<details><summary><code>Byte</code> _state</summary><h3>Summary:</h3><p>The state.</p><hr /></details>

___
## Properties

<details><summary><code>LingerOption</code> LingerState</summary><h3>Summary:</h3><p>Gets or sets the value of the connection's linger option.</p><hr /></details>
<details><summary><code>UInt16</code> MaxPayloadSize</summary><h3>Summary:</h3><p>Gets the maximum size of the payload.</p><hr /></details>
<details><summary><code>Boolean</code> NoDelay</summary><h3>Summary:</h3><p>Enables or disables delay when send or receive buffers are full.</p><hr /></details>
<details><summary><code>Int32</code> Port</summary><h3>Summary:</h3><p>Gets the port.</p><hr /></details>
<details><summary><code>Int32</code> ReceiveBufferSize</summary><h3>Summary:</h3><p>Gets or sets the size of the receive buffer in bytes.</p><hr /></details>
<details><summary><code>Int32</code> ReceiveTimeout</summary><h3>Summary:</h3><p>Gets or sets the receive time out value of the connection in seconds.</p><hr /></details>
<details><summary><code>Int32</code> SendBufferSize</summary><h3>Summary:</h3><p>Gets or sets the size of the send buffer in bytes.</p><hr /></details>
<details><summary><code>Int32</code> SendTimeout</summary><h3>Summary:</h3><p>Gets or sets the send time out value of the connection in seconds.</p><hr /></details>
<details><summary><code>String</code> ServerAddress</summary><h3>Summary:</h3><p>Gets the server address.</p><hr /></details>

___
## Events

<details><summary><code>CommandDataReceivedHandler</code> DataReceived</summary><h3>Summary:</h3><p>Occurs when data from a client is received.</p><hr /></details>
<details><summary><code>DisconnectedHandler</code> Disconnected</summary><h3>Summary:</h3><p>called than the client is Disconnected.</p><hr /></details>
<details><summary><code>Action<PingPacket></code> Ping</summary><h3>Summary:</h3><p>called than a ping is received.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> AddCommand(<code>DeserializePacketHandler<Object></code> deserialize, <code>UInt32[]</code> commandIDs)</summary><h3>Summary:</h3><p>add commands deserializers.</p><h3>Parameter:</h3><p><ul><li><code>deserialize</code> - The deserialize handler.</li><li><code>commandIDs</code> - A variable-length parameters list containing command ids.</li></ul></p><hr /></details>
<details><summary><code>void</code> AddDataReceivedCallback(<code>UInt32</code> commandID, <code>DataReceivedHandler</code> callback)</summary><h3>Summary:</h3><p>add a data received callback.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>callback</code> - The callback.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> BeginSendData(<code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Begins send data.</p><h3>Parameter:</h3><p><ul><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> Configure()</summary><h3>Summary:</h3><p>Called after the <a href="Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System#int32)">Exomia.Network.ClientBase.Connect(System.Net.IPAddress[],System.Int32,System.Action{Exomia.Network.ClientBase},System.Int32)</a> method directly after the socket is successfully created.</p><hr /></details>
<details><summary><code>Boolean</code> Connect(<code>IPAddress[]</code> ipAddresses, <code>Int32</code> port, <code>Action<ClientBase></code> overwriteConfigure = null, <code>Int32</code> timeout = 10)</summary><h3>Summary:</h3><p>try's to connect the client to a server.</p><h3>Parameter:</h3><p><ul><li><code>ipAddresses</code> - The ip addresses.</li><li><code>port</code> - The port.</li><li><code>overwriteConfigure</code> - (Optional) Overwrite the default configuration.</li><li><code>timeout</code> - (Optional) The timeout in seconds</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Connect(<code>String</code> serverAddress, <code>Int32</code> port, <code>Action<ClientBase></code> overwriteConfigure = null, <code>Int32</code> timeout = 10)</summary><h3>Summary:</h3><p>try's to connect the client to a server.</p><h3>Parameter:</h3><p><ul><li><code>serverAddress</code> - The server address.</li><li><code>port</code> - The port.</li><li><code>overwriteConfigure</code> - (Optional) Overwrite the default configuration.</li><li><code>timeout</code> - (Optional) The timeout in seconds</li></ul></p><hr /></details>
<details><summary><code>void</code> DeserializeData(<code>DeserializePacketInfo&</code> deserializePacketInfo)</summary><h3>Summary:</h3><p>Deserialize data.</p><h3>Parameter:</h3><p><ul><li><code>deserializePacketInfo</code> - Information describing the deserialize packet.</li></ul></p><hr /></details>
<details><summary><code>void</code> Disconnect()</summary><h3>Summary:</h3><p>call to disconnect from a server.</p><hr /></details>
<details><summary><code>void</code> Disconnect(<code>DisconnectReason</code> reason)</summary><h3>Summary:</h3><p>Disconnects the given reason.</p><h3>Parameter:</h3><p><ul><li><code>reason</code> - The reason to disconnect.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>void</code> ReceiveAsync()</summary><h3>Summary:</h3><p>Receive asynchronous.</p><hr /></details>
<details><summary><code>Boolean</code> RemoveCommands(<code>UInt32[]</code> commandIDs)</summary><h3>Summary:</h3><p>Removes the commands described by commandIDs.</p><h3>Parameter:</h3><p><ul><li><code>commandIDs</code> - A variable-length parameters list containing command ids.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveDataReceivedCallback(<code>UInt32</code> commandID, <code>DataReceivedHandler</code> callback)</summary><h3>Summary:</h3><p>remove a data received callback.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>callback</code> - The callback.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>Byte[]</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>T&</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendPing()</summary><h3>Summary:</h3><p>send a ping command to the server.</p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<PingPacket>></code> SendRPing()</summary><h3>Summary:</h3><p>send a ping command to the server.</p><hr /></details>
<details><summary><code>Boolean</code> TryCreateSocket(<code>Socket&</code> socket)</summary><h3>Summary:</h3><p>Attempts to create socket.</p><h3>Parameter:</h3><p><ul><li><code>socket</code> - [out] The socket.</li></ul></p><hr /></details>

___
## Static Fields

<details><summary><code>Byte</code> RECEIVE_FLAG</summary><h3>Summary:</h3><p>The receive flag.</p><hr /></details>
<details><summary><code>Byte</code> SEND_FLAG</summary><h3>Summary:</h3><p>The send flag.</p><hr /></details>

___
# <code>CompressionMode</code>

Values that represent CompressionMode.  MASK 0b00111000.
```csharp
public enum Exomia.Network.CompressionMode
    : Enum, IComparable, IFormattable, IConvertible

```

## Enum

<details><summary><code>0</code> None</summary><h3>Summary:</h3><p>None</p><hr /></details>
<details><summary><code>8</code> Lz4</summary><h3>Summary:</h3><p>LZ4</p><hr /></details>
<details><summary><code>16</code> Unused1</summary><h3>Summary:</h3><p>Unused1</p><hr /></details>
<details><summary><code>24</code> Unused2</summary><h3>Summary:</h3><p>Unused2</p><hr /></details>
<details><summary><code>32</code> Unused3</summary><h3>Summary:</h3><p>Unused3</p><hr /></details>
<details><summary><code>40</code> Unused4</summary><h3>Summary:</h3><p>Unused4</p><hr /></details>
<details><summary><code>48</code> Unused5</summary><h3>Summary:</h3><p>Unused5</p><hr /></details>
<details><summary><code>56</code> Unused6</summary><h3>Summary:</h3><p>Unused6</p><hr /></details>

___
# <code>DisconnectReason</code>

Values that represent DisconnectReason.
```csharp
public enum Exomia.Network.DisconnectReason
    : Enum, IComparable, IFormattable, IConvertible

```

## Enum

<details><summary><code>0</code> Unspecified</summary><h3>Summary:</h3><p>Unspecified/Unknown Reason</p><hr /></details>
<details><summary><code>1</code> Graceful</summary><h3>Summary:</h3><p>Graceful</p><hr /></details>
<details><summary><code>2</code> Aborted</summary><h3>Summary:</h3><p>Aborted</p><hr /></details>
<details><summary><code>3</code> Error</summary><h3>Summary:</h3><p>Error</p><hr /></details>

___
# <code>EncryptionMode</code>

Values that represent EncryptionMode.  MASK 0b00000111.
```csharp
public enum Exomia.Network.EncryptionMode
    : Enum, IComparable, IFormattable, IConvertible

```

## Enum

<details><summary><code>0</code> None</summary><h3>Summary:</h3><p>None</p><hr /></details>
<details><summary><code>4</code> End2End</summary><h3>Summary:</h3><p>End2End</p><hr /></details>

___
# <code>IClient</code>

IClient interface.
```csharp
public interface Exomia.Network.IClient
    : IDisposable

```

## Methods

<details><summary><code>Boolean</code> Connect(<code>String</code> serverAddress, <code>Int32</code> port, <code>Action<ClientBase></code> overwriteConfigure = null, <code>Int32</code> timeout = 10)</summary><h3>Summary:</h3><p>try's to connect the client to a server.</p><h3>Parameter:</h3><p><ul><li><code>serverAddress</code> - The server address.</li><li><code>port</code> - The port.</li><li><code>overwriteConfigure</code> - (Optional) Overwrite the default configuration.</li><li><code>timeout</code> - (Optional) The timeout in seconds</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Connect(<code>IPAddress[]</code> ipAddresses, <code>Int32</code> port, <code>Action<ClientBase></code> overwriteConfigure = null, <code>Int32</code> timeout = 10)</summary><h3>Summary:</h3><p>try's to connect the client to a server.</p><h3>Parameter:</h3><p><ul><li><code>ipAddresses</code> - The ip addresses.</li><li><code>port</code> - The port.</li><li><code>overwriteConfigure</code> - (Optional) Overwrite the default configuration.</li><li><code>timeout</code> - (Optional) The timeout in seconds</li></ul></p><hr /></details>
<details><summary><code>void</code> Disconnect()</summary><h3>Summary:</h3><p>call to disconnect from a server.</p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>Byte[]</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> Send(<code>UInt32</code> commandID, <code>T&</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendPing()</summary><h3>Summary:</h3><p>send a ping command to the server.</p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length of data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - ISerializable.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>DeserializePacketHandler<TResult></code> deserialize)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<TResult>></code> SendR(<code>UInt32</code> commandID, <code>T&</code> data, <code>DeserializePacketHandler<TResult></code> deserialize, <code>TimeSpan</code> timeout)</summary><h3>Summary:</h3><p>send data to the server.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>deserialize</code> - The deserialize.</li><li><code>timeout</code> - The timeout.</li></ul></p><hr /></details>
<details><summary><code>Task<Response<PingPacket>></code> SendRPing()</summary><h3>Summary:</h3><p>send a ping command to the server.</p><hr /></details>

___
# <code>IServer<TServerClient></code>

Interface for server.
```csharp
public interface Exomia.Network.IServer<TServerClient>
    : IDisposable

```

## Methods

<details><summary><code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Sends data to the client.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Sends data to the client.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Sends data to the client.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - The serializable.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>T1&</code> data, <code>UInt32</code> responseID)</summary><h3>Summary:</h3><p>Sends data to the client.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>responseID</code> - Identifier for the response.</li></ul></p><hr /></details>
<details><summary><code>void</code> SendToAll(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>Sends data to all clients.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li></ul></p><hr /></details>
<details><summary><code>void</code> SendToAll(<code>UInt32</code> commandID, <code>Byte[]</code> data)</summary><h3>Summary:</h3><p>Sends data to all clients.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>
<details><summary><code>void</code> SendToAll(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)</summary><h3>Summary:</h3><p>Sends data to all clients.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>serializable</code> - The serializable.</li></ul></p><hr /></details>
<details><summary><code>void</code> SendToAll(<code>UInt32</code> commandID, <code>T1&</code> data)</summary><h3>Summary:</h3><p>Sends data to all clients.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>data</code> - The data.</li></ul></p><hr /></details>

___
# <code>IServerClient</code>

Interface for server client.
```csharp
public interface Exomia.Network.IServerClient

```

## Properties

<details><summary><code>IPAddress</code> IPAddress</summary><h3>Summary:</h3><p>Gets the IP address.</p><hr /></details>
<details><summary><code>DateTime</code> LastReceivedPacketTimeStamp</summary><h3>Summary:</h3><p>Gets the Date/Time of the last received packet time stamp.</p><hr /></details>

___
# <code>Packet</code>

Packet readonly struct.
```csharp
public struct Exomia.Network.Packet

```

## Constructors

<details><summary><code>.ctor</code> Packet(<code>Byte[]</code> buffer, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network#packet">Exomia.Network.Packet</a> struct.</p><h3>Parameter:</h3><p><ul><li><code>buffer</code> - The buffer.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>Byte[]</code> Buffer</summary><h3>Summary:</h3><p>The buffer.</p><hr /></details>
<details><summary><code>Int32</code> Length</summary><h3>Summary:</h3><p>The length.</p><hr /></details>
<details><summary><code>Int32</code> Offset</summary><h3>Summary:</h3><p>The offset.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>String</code> ToString()<br /></dl>
<details><summary><code>String</code> ToString(<code>Encoding</code> encoding)</summary><h3>Summary:</h3><p>Convert this packets raw data into a string representation.</p><h3>Parameter:</h3><p><ul><li><code>encoding</code> - The encoding.</li></ul></p><hr /></details>

___
# <code>Response<TResult></code>

A response.
```csharp
public struct Exomia.Network.Response<TResult>

```

## Constructors

<details><summary><code>.ctor</code> Response`1(<code>TResult&</code> result, <code>SendError</code> sendError)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network#response`1">Exomia.Network.Response`1</a> struct.</p><h3>Parameter:</h3><p><ul><li><code>result</code> - The result.</li><li><code>sendError</code> - The send error.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>TResult</code> Result</summary><h3>Summary:</h3><p>The result.</p><hr /></details>
<details><summary><code>SendError</code> SendError</summary><h3>Summary:</h3><p>The send error.</p><hr /></details>

___
# <code>SendError</code>

Values that represent SendError.
```csharp
public enum Exomia.Network.SendError
    : Enum, IComparable, IFormattable, IConvertible

```

## Enum

<details><summary><code>0</code> None</summary><h3>Summary:</h3><p>No error, all good</p><hr /></details>
<details><summary><code>1</code> Socket</summary><h3>Summary:</h3><p>A socket exception is occured</p><hr /></details>
<details><summary><code>2</code> Disposed</summary><h3>Summary:</h3><p>The socket was disposed</p><hr /></details>
<details><summary><code>3</code> Invalid</summary><h3>Summary:</h3><p>The SEND_FLAG is not set</p><hr /></details>
<details><summary><code>4</code> Unknown</summary><h3>Summary:</h3><p>Unknown error occured</p><hr /></details>

___
# <code>ServerBase<T, TServerClient></code>

A server base.
```csharp
public abstract class Exomia.Network.ServerBase<T, TServerClient>
    : IServer<TServerClient>, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ServerBase`2(<code>Byte</code> listenerCount = 1)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network#serverbase`2">Exomia.Network.ServerBase`2</a> class.</p><h3>Parameter:</h3><p><ul><li><code>listenerCount</code> - (Optional) The listener count.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>BigDataHandler</code> _bigDataHandler</summary><h3>Summary:</h3><p>The big data handler.</p><hr /></details>
<details><summary><code>Dictionary<T, TServerClient></code> _clients</summary><h3>Summary:</h3><p>The clients.</p><hr /></details>
<details><summary><code>CompressionMode</code> _compressionMode</summary><h3>Summary:</h3><p>The compression mode.</p><hr /></details>
<details><summary><code>EncryptionMode</code> _encryptionMode</summary><h3>Summary:</h3><p>The encryption mode.</p><hr /></details>
<details><summary><code>Socket</code> _listener</summary><h3>Summary:</h3><p>The listener.</p><hr /></details>
<details><summary><code>Int32</code> _port</summary><h3>Summary:</h3><p>The port.</p><hr /></details>
<details><summary><code>Byte</code> _state</summary><h3>Summary:</h3><p>The state.</p><hr /></details>

___
## Properties

<details><summary><code>LingerOption</code> LingerState</summary><h3>Summary:</h3><p>Gets or sets the value of the connection's linger option.</p><hr /></details>
<details><summary><code>UInt16</code> MaxPayloadSize</summary><h3>Summary:</h3><p>Gets the maximum size of the payload.</p><hr /></details>
<details><summary><code>Boolean</code> NoDelay</summary><h3>Summary:</h3><p>Enables or disables delay when send or receive buffers are full.</p><hr /></details>
<details><summary><code>Int32</code> Port</summary><h3>Summary:</h3><p>Gets the port.</p><hr /></details>
<details><summary><code>Int32</code> ReceiveBufferSize</summary><h3>Summary:</h3><p>Gets or sets the size of the receive buffer in bytes.</p><hr /></details>
<details><summary><code>Int32</code> ReceiveTimeout</summary><h3>Summary:</h3><p>Gets or sets the receive time out value of the connection in seconds.</p><hr /></details>
<details><summary><code>Int32</code> SendBufferSize</summary><h3>Summary:</h3><p>Gets or sets the size of the send buffer in bytes.</p><hr /></details>
<details><summary><code>Int32</code> SendTimeout</summary><h3>Summary:</h3><p>Gets or sets the send time out value of the connection in seconds.</p><hr /></details>

___
## Events

<details><summary><code>ClientActionHandler<TServerClient></code> ClientConnected</summary><h3>Summary:</h3><p>Called than a client is connected.</p><hr /></details>
<details><summary><code>ClientCommandDataReceivedHandler<TServerClient></code> ClientDataReceived</summary><h3>Summary:</h3><p>Occurs when data from a client is received.</p><hr /></details>
<details><summary><code>ClientDisconnectHandler<TServerClient></code> ClientDisconnected</summary><h3>Summary:</h3><p>Called than a client is disconnected.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> AddCommand(<code>DeserializePacketHandler<Object></code> deserialize, <code>UInt32[]</code> commandIDs)</summary><h3>Summary:</h3><p>add commands deserializers.</p><h3>Parameter:</h3><p><ul><li><code>deserialize</code> - The deserialize handler.</li><li><code>commandIDs</code> - A variable-length parameters list containing command ids.</li></ul></p><hr /></details>
<details><summary><code>void</code> AddDataReceivedCallback(<code>UInt32</code> commandID, <code>ClientDataReceivedHandler<TServerClient></code> callback)</summary><h3>Summary:</h3><p>add a data received callback.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>callback</code> - ClientDataReceivedHandler{Socket|Endpoint}</li></ul></p><hr /></details>
<details><summary><code>void</code> Configure()</summary><h3>Summary:</h3><p>Called after the <a href="Exomia.Network.ServerBase`2.Run(System.Int32,System.Action{Exomia.Network#serverbase{`0,`1}})">Exomia.Network.ServerBase`2.Run(System.Int32,System.Action{Exomia.Network.ServerBase{`0,`1}})</a> method directly after the socket is successfully created.</p><hr /></details>
<details><summary><code>Boolean</code> CreateServerClient(<code>TServerClient&</code> serverClient)</summary><h3>Summary:</h3><p>Create a new ServerClient than a client connects.</p><h3>Parameter:</h3><p><ul><li><code>serverClient</code> - [out] out new ServerClient.</li></ul></p><hr /></details>
<details><summary><code>void</code> DeserializeData(<code>T</code> arg0, <code>DeserializePacketInfo&</code> deserializePacketInfo)</summary><h3>Summary:</h3><p>Deserialize data.</p><h3>Parameter:</h3><p><ul><li><code>arg0</code> - Socket|Endpoint.</li><li><code>deserializePacketInfo</code> - Information describing the deserialize packet.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> InvokeClientDisconnect(<code>T</code> arg0, <code>DisconnectReason</code> reason)</summary><h3>Summary:</h3><p>Executes the client disconnect on a different thread, and waits for the result.</p><h3>Parameter:</h3><p><ul><li><code>arg0</code> - Socket|Endpoint.</li><li><code>reason</code> - DisconnectReason.</li></ul></p><hr /></details>
<details><summary><code>void</code> InvokeClientDisconnect(<code>TServerClient</code> client, <code>DisconnectReason</code> reason)</summary><h3>Summary:</h3><p>Executes the client disconnect on a different thread, and waits for the result.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>reason</code> - DisconnectReason.</li></ul></p><hr /></details>
<details><summary><code>void</code> ListenAsync()</summary><h3>Summary:</h3><p>Listen asynchronous.</p><hr /></details>
<details><summary><code>void</code> OnAfterClientDisconnect(<code>TServerClient</code> client)</summary><h3>Summary:</h3><p>called after <a href="Exomia.Network.ServerBase`2.InvokeClientDisconnect(`1,Exomia.Network#disconnectreason)">Exomia.Network.ServerBase`2.InvokeClientDisconnect(`1,Exomia.Network.DisconnectReason)</a>.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnClientConnected(<code>TServerClient</code> client)</summary><h3>Summary:</h3><p>Called than a new client is connected.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnClientDisconnected(<code>TServerClient</code> client, <code>DisconnectReason</code> reason)</summary><h3>Summary:</h3><p>Called then the client is disconnected.</p><h3>Parameter:</h3><p><ul><li><code>client</code> - The client.</li><li><code>reason</code> - DisconnectReason.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnDispose(<code>Boolean</code> disposing)</summary><h3>Summary:</h3><p>OnDispose.</p><h3>Parameter:</h3><p><ul><li><code>disposing</code> - disposing.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> OnRun(<code>Int32</code> port, <code>Socket&</code> listener)</summary><h3>Summary:</h3><p>Executes the run action.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - Port.</li><li><code>listener</code> - [out] The listener.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> RemoveCommands(<code>UInt32[]</code> commandIDs)</summary><h3>Summary:</h3><p>Removes the commands described by commandIDs.</p><h3>Parameter:</h3><p><ul><li><code>commandIDs</code> - A variable-length parameters list containing command ids.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveDataReceivedCallback(<code>UInt32</code> commandID, <code>ClientDataReceivedHandler<TServerClient></code> callback)</summary><h3>Summary:</h3><p>remove a data received callback.</p><h3>Parameter:</h3><p><ul><li><code>commandID</code> - Identifier for the command.</li><li><code>callback</code> - ClientDataReceivedHandler{Socket|Endpoint}</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Run(<code>Int32</code> port, <code>Action<ServerBase<T, TServerClient>></code> overwriteConfigure = null)</summary><h3>Summary:</h3><p>Runs.</p><h3>Parameter:</h3><p><ul><li><code>port</code> - The port.</li><li><code>overwriteConfigure</code> - (Optional) Overwrite the default configuration.</li></ul></p><hr /></details>
<details><summary><code>SendError</code> SendTo(<code>T</code> arg0, <code>PacketInfo&</code> packetInfo)</summary><h3>Summary:</h3><p>Sends to.</p><h3>Parameter:</h3><p><ul><li><code>arg0</code> - Socket|Endpoint.</li><li><code>packetInfo</code> - Information describing the packet.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length, <code>UInt32</code> responseID)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>Byte[]</code> data, <code>UInt32</code> responseID)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>ISerializable</code> serializable, <code>UInt32</code> responseID)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>SendError</code> SendTo(<code>TServerClient</code> client, <code>UInt32</code> commandID, <code>T1&</code> data, <code>UInt32</code> responseID)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> SendToAll(<code>UInt32</code> commandID, <code>Byte[]</code> data, <code>Int32</code> offset, <code>Int32</code> length)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> SendToAll(<code>UInt32</code> commandID, <code>Byte[]</code> data)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> SendToAll(<code>UInt32</code> commandID, <code>T1&</code> data)<br /></dl>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> SendToAll(<code>UInt32</code> commandID, <code>ISerializable</code> serializable)<br /></dl>

___
## Static Fields

<details><summary><code>Int32</code> CLOSE_TIMEOUT</summary><h3>Summary:</h3><p>The close timeout.</p><hr /></details>
<details><summary><code>Byte</code> RECEIVE_FLAG</summary><h3>Summary:</h3><p>The receive flag.</p><hr /></details>
<details><summary><code>Byte</code> SEND_FLAG</summary><h3>Summary:</h3><p>The send flag.</p><hr /></details>

___
# <code>ServerClientBase<T></code>

A server client base.
```csharp
public abstract class Exomia.Network.ServerClientBase<T>
    : IServerClient

```

## Constructors

<details><summary><code>.ctor</code> ServerClientBase`1()</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Network#serverclientbase`1">Exomia.Network.ServerClientBase`1</a> class.</p><hr /></details>

___
## Fields

<details><summary><code>T</code> _arg0</summary><h3>Summary:</h3><p>Socket|Endpoint.</p><hr /></details>

___
## Properties

<details><summary><code>T</code> Arg0</summary><h3>Summary:</h3><p>Gets the argument 0.</p><hr /></details>
<details><summary><code>IPAddress</code> IPAddress</summary><h3>Summary:</h3><p>Gets the IP address.</p><hr /></details>
<details><summary><code>DateTime</code> LastReceivedPacketTimeStamp</summary><h3>Summary:</h3><p>Gets the Date/Time of the last received packet time stamp.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> SetLastReceivedPacketTimeStamp()</summary><h3>Summary:</h3><p>Sets last received packet time stamp.</p><hr /></details>

___
