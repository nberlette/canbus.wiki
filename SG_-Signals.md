# `SG_:` Signals

> Follows the parent Message Definition (BO_), without any blank lines between them.

> Must begin with a single whitespace indentation.

## Syntax
```
 SG_ <Mnemonic> : <StartBit>|<BitLength>@<Endianness><Signedness> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```
* `Signedness`: + = unsigned; - = signed  
* `Endianness`: 1 = little-endian, Intel; 0 = big-endian, Motorola 
* `factor`: decimal number multiplied with signal value (default `1`)
* `offset`: decimal number added to signal value (default `0`)
* `[<min>|<max>]`: relative to factor and offset. See below.

### Examples

```
 SG_ BattVoltage : 0|8@1+ (.1,0) [0|25.5] "volts" Vector__XXX
```
- **0.1** (factor)  x **255** (8-bit range) = **25.5**
```
 SG_ EngineRPM : 8|12@1+ (0.125,0) [0|512] "" Vector__XXX
```  
- 12-bit signal (0-4095 decimal)  if factor=0.125, `(0.125,0)`, then 0 to 512, `[0|512]`, is an acceptable range
```
 SG_ FuelLevel : 8|16@1+ (0.00625,0) [0|16.5] "gallons" Vector__XXX
```  
- 16-bit signal (0-65535 decimal) if factor=0.00625, `(0.00625,0)`, then 0 to 16.5, `[0|16.5]`, is an acceptable range

------

## Multiplexed Signals

```
 SG_ <Mnemonic> [M|m<M-ID>] : <Start>|<Length>@<ByteOrder><+Unsigned|-Signed> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```

* [M]: If M than this signals contains a multiplexer identifier.  
* [M-ID]: Signal definition is only used if the value of the multiplexer signal equals to this value.  
