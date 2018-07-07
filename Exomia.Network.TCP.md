## `TcpServerApmBase<TServerClient>`

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() |  | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) |  | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) |  | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


## `TcpServerEapBase<TServerClient>`

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() |  | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) |  | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) |  | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


