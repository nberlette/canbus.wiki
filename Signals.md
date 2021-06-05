## Basic Syntax
```
 SG_ <Mnemonic> : <StartBit>|<BitLength>@<ByteOrder><+Unsigned|-Signed> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```
`SignedValue`: + = unsigned; - = signed  
`ByteOrder` (endianness): 1 = little-endian, Intel; 0 = big-endian, Motorola 
`[<min>|<max>]`: relative to **factor**. See examples below.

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

## Signal Values

```
VAL_ <CAN-ID> <SignalName> <Name|Definition> ;
```
```
VAL_TABLE_ <Name> <Definition> ;
```
* List of `IntValue "StringValue"` pairs, separated by whitespaces