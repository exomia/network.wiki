## `TcpClientApm`

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : ClientBase, IClient, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | TcpClientApm(`UInt16` maxPacketSize = 65520) | Initializes a new instance of the [Exomia.Network.ClientBase](Exomia.Network#clientbase) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | BeginSendData(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseID) | Begins send data. | 
| `void` | OnDispose(`Boolean` disposing) | OnDispose. | 
| `void` | ReceiveAsync() | Receive asynchronous. | 
| `Boolean` | TryCreateSocket(`Socket&` socket) | Attempts to create socket. | 


## `TcpClientEap`

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : ClientBase, IClient, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | TcpClientEap(`UInt16` maxPacketSize = 65520) | Initializes a new instance of the [Exomia.Network.ClientBase](Exomia.Network#clientbase) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | BeginSendData(`UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseID) | Begins send data. | 
| `void` | OnDispose(`Boolean` disposing) | OnDispose. | 
| `void` | ReceiveAsync() | Receive asynchronous. | 
| `Boolean` | TryCreateSocket(`Socket&` socket) | Attempts to create socket. | 


## `TcpServerApmBase<TServerClient>`

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | TcpServerApmBase`1(`Int32` maxPacketSize = 65520) |  | 


Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() | Listen asynchronous. | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) |  | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) | Executes the run action. | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


## `TcpServerEapBase<TServerClient>`

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | TcpServerEapBase`1(`UInt32` expectedMaxClient = 32, `Int32` maxPacketSize = 65520) |  | 


Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | _maxPacketSize | _maxPacketSize. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ListenAsync() |  | 
| `void` | OnAfterClientDisconnect(`Socket` arg0) |  | 
| `Boolean` | OnRun(`Int32` port, `Socket&` listener) | Executes the run action. | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


