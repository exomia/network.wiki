## `UdpServerApmBase<TServerClient>`

A UDP-Server build with the "Asynchronous Programming Model" (APM)
```csharp
public abstract class Exomia.Network.UDP.UdpServerApmBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<EndPoint>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | SendTo(`EndPoint` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


## `UdpServerEapBase<TServerClient>`

A UDP-Server build with the "Event-based Asynchronous Pattern" (EAP)
```csharp
public abstract class Exomia.Network.UDP.UdpServerEapBase<TServerClient>
    : ServerBase<EndPoint, TServerClient>, IServer<EndPoint>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SendError` | SendTo(`EndPoint` arg0, `UInt32` commandid, `Byte[]` data, `Int32` offset, `Int32` length, `UInt32` responseid) |  | 


