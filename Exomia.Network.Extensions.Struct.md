# <code>FromBytesExtensions</code>

from bytes extensions.
```csharp
public static class Exomia.Network.Extensions.Struct.FromBytesExtensions

```

## Static Methods

<details><summary><code>void</code> FromBytes(this <code>Byte[]</code> arr, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>void</code> FromBytes(this <code>Byte[]</code> arr, <code>Int32</code> offset, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytes(this <code>Byte[]</code> arr)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytes(this <code>Byte[]</code> arr, <code>Int32</code> offset)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li></ul></p><hr /></details>
<details><summary><code>void</code> FromBytesUnsafe(this <code>Byte[]</code> arr, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>void</code> FromBytesUnsafe(this <code>Byte[]</code> arr, <code>Int32</code> offset, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytesUnsafe(this <code>Byte[]</code> arr)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytesUnsafe(this <code>Byte[]</code> arr, <code>Int32</code> offset)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li></ul></p><hr /></details>
<details><summary><code>void</code> FromBytesUnsafe2(this <code>Byte[]</code> arr, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>void</code> FromBytesUnsafe2(this <code>Byte[]</code> arr, <code>Int32</code> offset, <code>T&</code> obj)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li><li><code>obj</code> - [out] out struct.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytesUnsafe2(this <code>Byte[]</code> arr)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li></ul></p><hr /></details>
<details><summary><code>T</code> FromBytesUnsafe2(this <code>Byte[]</code> arr, <code>Int32</code> offset)</summary><h3>Summary:</h3><p>converts a byte array into a struct.</p><h3>Parameter:</h3><p><ul><li><code>arr</code> - The byte array.</li><li><code>offset</code> - The offset.</li></ul></p><hr /></details>

___
# <code>ToBytesExtensions</code>

to bytes extensions.
```csharp
public static class Exomia.Network.Extensions.Struct.ToBytesExtensions

```

## Static Methods

<details><summary><code>Byte[]</code> ToBytes(this <code>T</code> data, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytes(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [out] out byte array.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytes(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32</code> offset, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [in,out] ref byte array.</li><li><code>offset</code> - offset.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>Byte[]</code> ToBytesUnsafe(this <code>T</code> data, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytesUnsafe(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [out] out byte array.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytesUnsafe(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32</code> offset, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [in,out] out byte array.</li><li><code>offset</code> - offset.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>Byte[]</code> ToBytesUnsafe2(this <code>T</code> data, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytesUnsafe2(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [out] out byte array.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>
<details><summary><code>void</code> ToBytesUnsafe2(this <code>T</code> data, <code>Byte[]&</code> arr, <code>Int32</code> offset, <code>Int32&</code> length)</summary><h3>Summary:</h3><p>converts a struct into a byte array.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - The data.</li><li><code>arr</code> - [in,out] out byte array.</li><li><code>offset</code> - offset.</li><li><code>length</code> - [out] out the size of T.</li></ul></p><hr /></details>

___
