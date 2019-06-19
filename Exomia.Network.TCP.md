## `TcpClientApm`

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : ClientBase, IClient, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | BeginSendData(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseID) | Begins send data. | 
| `void` | OnDispose(`Boolean` disposing) | inheritdoc | 
| `void` | ReceiveAsync() | Receive asynchronous. | 
| `Boolean` | TryCreateSocket(`Socket&` socket) | Attempts to create socket. | 


## `TcpClientEap`

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : ClientBase, IClient, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | BeginSendData(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseID) | Begins send data. | 
| `void` | OnDispose(`Boolean` disposing) | inheritdoc | 
| `void` | ReceiveAsync() | Receive asynchronous. | 
| `Boolean` | TryCreateSocket(`Socket&` socket) | Attempts to create socket. | 


## `TcpServerApmBase<TServerClient>`

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() | Listen asynchronous. | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) | inheritdoc | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) | Executes the run action. | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) | inheritdoc | 


## `TcpServerEapBase<TServerClient>`

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() | inheritdoc | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) | inheritdoc | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) | Executes the run action. | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) | inheritdoc | 


