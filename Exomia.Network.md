## `ClientBase`

A TCP/UDP-Client base.
```csharp
public abstract class Exomia.Network.ClientBase
    : IClient, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Port | Port. | 
| `String` | ServerAddress | ServerAddress. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `DisconnectedHandler` | Disconnected | called than the client is Disconnected. | 
| `Action<PingPacket>` | Ping | called than a ping is received. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddCommand(`UInt32` commandid, `DeserializePacketHandler<Object>` deserialize) | add a command. | 
| `void` | AddDataReceivedCallback(`UInt32` commandid, `DataReceivedHandler` callback) | add a data received callback. | 
| `Boolean` | Connect(`IPAddress[]` ipAddresses, `Int32` port, `Int32` timeout = 10) |  | 
| `Boolean` | Connect(`String` serverAddress, `Int32` port, `Int32` timeout = 10) |  | 
| `void` | Disconnect() |  | 
| `void` | Dispose() |  | 
| `void` | RemoveCommand(`UInt32` commandid) | remove a command. | 
| `void` | RemoveDataReceivedCallback(`UInt32` commandid, `DataReceivedHandler` callback) | remove a data received callback. | 
| `SendError` | Send(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length) |  | 
| `SendError` | Send(`UInt32` commandid, `ISerializable` serializable) |  | 
| `SendError` | Send(`UInt32` commandid, `T&` data) |  | 
| `SendError` | SendPing() |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<PingPacket>>` | SendRPing() |  | 


## `CommandID`

CommandID.
```csharp
public static class Exomia.Network.CommandID

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt32` | CONNECT | CONNECT_ID. | 
| `UInt32` | DISCONNECT | DISCONNECT_ID. | 
| `UInt32` | PING | PING_ID. | 


## `CompressionMode`

Values that represent CompressionMode.  MASK 0b00111000.
```csharp
public enum Exomia.Network.CompressionMode
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `None` | None | None | 
| `Lz4` | Lz4 | LZ4 | 


## `DisconnectReason`

can be used to determine if a client has disconnected properly.
```csharp
public enum Exomia.Network.DisconnectReason
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `Unspecified` | Unspecified | Unspecified/Unknown Reason | 
| `Graceful` | Graceful | Graceful | 
| `Aborted` | Aborted | Aborted | 
| `Error` | Error | Error | 


## `EncryptionMode`

Values that represent EncryptionMode.  MASK 0b00000111.
```csharp
public enum Exomia.Network.EncryptionMode
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `None` | None | None | 
| `End2End` | End2End | End2End | 


## `IClient`

IClient interface.
```csharp
public interface Exomia.Network.IClient
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Connect(`String` serverAddress, `Int32` port, `Int32` timeout = 10) | try's to connect the client to a server. | 
| `Boolean` | Connect(`IPAddress[]` ipAddresses, `Int32` port, `Int32` timeout = 10) | try's to connect the client to a server. | 
| `void` | Disconnect() | call to disconnect from a server. | 
| `SendError` | Send(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length) | send data to the server. | 
| `SendError` | Send(`UInt32` commandid, `ISerializable` serializable) | send data to the server. | 
| `SendError` | Send(`UInt32` commandid, `T&` data) | send data to the server. | 
| `SendError` | SendPing() | send a ping command to the server. | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `ISerializable` serializable, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `DeserializePacketHandler<TResult>` deserialize) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `TimeSpan` timeout) |  | 
| `Task<Response<TResult>>` | SendR(`UInt32` commandid, `T&` data, `DeserializePacketHandler<TResult>` deserialize, `TimeSpan` timeout) |  | 
| `Task<Response<PingPacket>>` | SendRPing() | send a ping command to the server. | 


## `Packet`

Packet readonly struct.
```csharp
public struct Exomia.Network.Packet

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte[]` | Buffer | Buffer. | 
| `Int32` | Length | Length. | 
| `Int32` | Offset | Offset. | 


## `Response<TResult>`

A response.
```csharp
public struct Exomia.Network.Response<TResult>

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `TResult` | Result | Result. | 
| `SendError` | SendError | SendError. | 


## `SendError`

Values that represent SendError.
```csharp
public enum Exomia.Network.SendError
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `None` | None | No error, all good | 
| `Socket` | Socket | A socket exception is occured | 
| `Disposed` | Disposed | The socket was disposed | 
| `Invalid` | Invalid | The SEND_FLAG is not set | 
| `Unknown` | Unknown | Unknown error occured | 


## `ServerBase<T, TServerClient>`

A server base.
```csharp
public abstract class Exomia.Network.ServerBase<T, TServerClient>
    : IServer<T>, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Port | Port. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `ClientActionHandler<T>` | ClientConnected | called than a client is connected. | 
| `ClientDisconnectHandler<T>` | ClientDisconnected | called than a client is disconnected. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddCommand(`UInt32` commandid, `DeserializePacketHandler<Object>` deserialize) | add a command. | 
| `void` | AddDataReceivedCallback(`UInt32` commandid, `ClientDataReceivedHandler<T, TServerClient>` callback) | add a data received callback. | 
| `void` | Dispose() |  | 
| `Boolean` | RemoveCommand(`UInt32` commandid) | remove a command. | 
| `void` | RemoveDataReceivedCallback(`UInt32` commandid, `ClientDataReceivedHandler<T, TServerClient>` callback) | remove a data received callback. | 
| `Boolean` | Run(`Int32` port) |  | 
| `SendError` | SendTo(`T` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 
| `SendError` | SendTo(`T` arg0, `UInt32` commandid, `ISerializable` serializable, `UInt32` responseid) |  | 
| `SendError` | SendTo(`T` arg0, `UInt32` commandid, `T1&` data, `UInt32` responseid) |  | 
| `void` | SendToAll(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length) |  | 
| `void` | SendToAll(`UInt32` commandid, `T1&` data) |  | 
| `void` | SendToAll(`UInt32` commandid, `ISerializable` serializable) |  | 


## `ServerClientBase<T>`

ServerClientBase{T} class.
```csharp
public abstract class Exomia.Network.ServerClientBase<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `EndPoint` | EndPoint | EndPoint. | 
| `IPAddress` | IPAddress | IPAddress. | 
| `DateTime` | LastReceivedPacketTimeStamp | LastReceivedPacketTimeStamp. | 


