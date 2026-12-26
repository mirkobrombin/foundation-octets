# octets

Bytes that grow, for Foundation programs that read and write binary formats.

- `Octets` holds bytes in one block of memory. `Push`, `Add`, `AddPart`, `AddText` and `AddBytes` work
  at the end, `At` and `Set` anywhere. A position past the end panics, as an array index does.
- `PushBig`, `PushLittle`, `Big`, `Little`, `SetBig` and `SetLittle` write and read numbers of one to
  eight bytes in either order, and `PushVarint` writes them in groups of seven bits.
- `PushCode` adds a character in UTF-8, by its code point.
- `Repeat` adds bytes from before the end again, as compressed data does.
- `Find`, `FindPart`, `Holds`, `Alike`, `Compare` and `Equal` search and compare. Do not compare secrets with
  them: how long they take tells where the bytes differ.
- `Text`, `Bytes` and `Hex` return the bytes as a string, as `bytes.Bytes` and as digits. `FromText`,
  `FromBytes` and `FromHex` go the other way.
- `Read` makes a `Reader`, which goes from the start to the end. What reaches past the end returns
  nothing and moves nothing, so data that is cut short is safe to read.
- `ZigZag` and `UnZigZag` map signed numbers to small ones without a sign, and `Unsigned` and `Signed`
  to the same 64 bits.
- `Widened`, `Narrowed` and `Single` turn the bits of real numbers of 16 and 32 bits into those of 64
  bits and back.

## Use

```
dependency octets ^0.1.1 registry foundation
```

```foundation
import octets

fn packed(name String, size u64) octets.Octets {
    var out = octets.New()
    const bytes = octets.FromText(name)
    out.PushBig(u64.From(bytes.Len()), 2)
    out.Add(bytes)
    out.PushBig(size, 8)
    out
}

fn nameIn($data octets.Octets) Option<String> {
    var from = octets.Read($data)
    const size = from.Big(2) else {
        return .None
    }
    from.Text(usize.From(size))
}
```

## License

MIT OR Apache-2.0.
