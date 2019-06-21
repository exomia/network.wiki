## `ConnectPacket`

A connect packet.
```csharp
public struct Exomia.Network.DefaultPackets.ConnectPacket

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `<Checksum>e__FixedBuffer` | Checksum | Gets the checksum[16]. | 


## `PingPacket`

A ping packet.
```csharp
public struct Exomia.Network.DefaultPackets.PingPacket

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | PingPacket(`Int64` timestamp) | Initializes a new instance of the [Exomia.Network.DefaultPackets.PingPacket](Exomia.Network.DefaultPackets#pingpacket) struct. | 


Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | Timestamp | The timestamp. | 


