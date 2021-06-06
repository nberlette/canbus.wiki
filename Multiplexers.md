# `SG_:` Signal Multiplexers


## Syntax

```perl6
 SG_ <Mnemonic> [M|m<M-ID>] : <Start>|<Length>@<ByteOrder><+Unsigned|-Signed> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```

* `M`: If M than this signals contains a multiplexer identifier.  
* `M-ID`: Signal definition is only used if the value of the multiplexer signal equals to this value.  