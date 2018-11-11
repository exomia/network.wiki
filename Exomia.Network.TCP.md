## `TcpClientApm`

A TCP/UDP-Client build with the "Asynchronous Programming Model" (APM)
```csharp
public class Exomia.Network.TCP.TcpClientApm
    : ClientBase, IClient, IDisposable

```

## `TcpClientEap`

A TCP-Client build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public class Exomia.Network.TCP.TcpClientEap
    : ClientBase, IClient, IDisposable

```

## `TcpServerApmBase<TServerClient>`

A TCP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.TCP.TcpServerApmBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


## `TcpServerEapBase<TServerClient>`

A TCP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.TCP.TcpServerEapBase<TServerClient>
    : ServerBase<Socket, TServerClient>, IServer<Socket>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | SendTo(`Socket` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


