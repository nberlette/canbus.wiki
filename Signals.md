# `SG_:` Signals

> Follows the parent Message Definition (BO_), without any blank lines between them.

> Must begin with a single whitespace indentation.

## Syntax
```perl6
 SG_ <Mnemonic> : <StartBit>|<BitLength>@<Endianness><Signedness> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```
* `Signedness`: + = unsigned; - = signed  
* `Endianness`: 1 = little-endian, Intel; 0 = big-endian, Motorola 
* `factor`: decimal number multiplied with signal value (default `1`)
* `offset`: decimal number added to signal value (default `0`)
* `[<min>|<max>]`: relative to factor and offset. See below.

### Examples

```perl6
 SG_ BattVoltage : 0|8@1+ (.1,0) [0|25.5] "volts" Vector__XXX
```
- **0.1** (factor)  x **255** (8-bit range) = **25.5**
```perl6
 SG_ EngineRPM : 8|12@1+ (0.125,0) [0|512] "" Vector__XXX
```  
- 12-bit signal (0-4095 decimal)  if factor=0.125, `(0.125,0)`, then 0 to 512, `[0|512]`, is an acceptable range
```perl6
 SG_ FuelLevel : 8|16@1+ (0.00625,0) [0|16.5] "gallons" Vector__XXX
```  
- 16-bit signal (0-65535 decimal) if factor=0.00625, `(0.00625,0)`, then 0 to 16.5, `[0|16.5]`, is an acceptable range

-----

## Signal Attributes

Attribute Name | Definition | Default Value
---------------|------------|---------
SigType | ```BA_DEF_  SG_ "SigType" ENUM "Default","Range","RangeSigned","Control","DTC";``` | ```BA_DEF_DEF_ "SigType" "Default";```
SystemSignalLongSymbol | ```BA_DEF_  SG_ "SystemSignalLongSymbol" STRING;``` | ```BA_DEF_DEF_  "SystemSignalLongSymbol" "";```
GenSigSendType | ```BA_DEF_  SG_ "GenSigSendType" ENUM "none","Cyclic","OnWrite","OnChange";``` | ```BA_DEF_DEF_ "GenSigSendType" "none";```
GenSigILSupport | ```BA_DEF_  SG_ "GenSigILSupport" ENUM "Yes","No";``` | ```BA_DEF_DEF_  "GenSigILSupport"  "Yes";```
GenSigCycleTime | ```BA_DEF_  SG_ "GenSigCycleTime" INT <min=0> <max=10000> ;``` | ```BA_DEF_DEF_ "GenSigCycleTime" 0;```
GenSigDelayTime | ```BA_DEF_  SG_ "GenSigDelayTime" INT <min=0> <max=10000> ;``` | ```BA_DEF_DEF_ "GenSigDelayTime" 0;```
GenSigStartDelayTime | ```BA_DEF_  SG_ "GenSigStartDelayTime" INT <min=0> <max=10000> ;``` | ```BA_DEF_DEF_ "GenSigStartDelayTime" 0;```
GenSigStartValue | ```BA_DEF_  SG_ "GenSigStartValue" INT <min=0> <max>;``` | ```BA_DEF_DEF_  "GenSigStartValue" 0;```
GenSigEVName | ```BA_DEF_  SG_ "GenSigEVName" STRING;``` | ```BA_DEF_DEF_  "GenSigEVName" "Env@<Node>_@<Signal>";```
