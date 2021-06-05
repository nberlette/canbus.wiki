# DBC Specification

## Network

### Version

`VERSION "<Number>"`

### Bus Speed

```
BS_: [speed-kbit/s]
```

### Board Units

```
BU_: Node1 Node2 Node3 Node4
```

List of all Board Units (Nodes) in the Network. Also known as NetworkNodes, ECUs, Transmitters/Receivers, Producers/Consumers, SendingNodes/ReceivingNodes, etc.

------

## Messages, Signals, and Comments

### Messages

```
BO_ <CAN-ID> <MessageName>: <MessageLength> <SendingNode>
```

* [CAN-ID]: in decimal (not hex), must be unique and not repeated in the document.
* [MessageLength]: in bytes.  

### Signals

```
 SG_ <Mnemonic> : <StartBit>|<BitLength>@<ByteOrder><+Unsigned|-Signed> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```
* [SignedValue]: + = unsigned; - = signed  
* [ByteOrder] (endianness): 1 = little-endian, Intel; 0 = big-endian, Motorola  
#### `[<min>|<max>]`: relative to **factor**. Example scenarios:
- ```SG_ BattVoltage : 0|8@1+ (.1,0) [0|25.5] "volts" Vector__XXX```
  - **0.1** (factor)  x **255** (8-bit range) = **25.5**
- ```SG_ EngineRPM : 8|12@1+ (0.125,0) [0|512] "" Vector__XXX```  
  - 12-bit signal (0-4095 decimal)  if factor=0.125, `(0.125,0)`, then 0 to 512, `[0|512]`, is an acceptable range
- ```SG_ FuelLevel : 8|16@1+ (0.00625,0) [0|16.5] "gallons" Vector__XXX```  
  - 16-bit signal (0-65535 decimal) if factor=0.00625, `(0.00625,0)`, then 0 to 16.5, `[0|16.5]`, is an acceptable range

### Multiplexed Signals

```
 SG_ <Mnemonic> [M|m<M-ID>] : <Start>|<Length>@<ByteOrder><+Unsigned|-Signed> (<factor>,<offset>) [<min>|<max>] "[unit]" [Receivers]
```

* [M]: If M than this signals contains a multiplexer identifier.  
* [M-ID]: Signal definition is only used if the value of the multiplexer signal equals to this value.  

### Signal Values

```
VAL_ <CAN-ID> <SignalsName> <Name|Definition> ;
```

#### Value Table
```
VAL_TABLE_ <Name> <Definition> ;
```
List of `IntValue "StringValue"` pairs, separated by whitespaces

### Comments

```
CM_ [BU_|BO_|SG_] [Node|CAN-ID] [SignalName] "<Comments>";

CM_  "<Comments>" ;

CM_ BU_  <NodeId> "<Comments>" ;

CM_ BO_  <CAN-ID> "<Comments>" ;

CM_ SG_  <CAN-ID> <SignalName> "<Comments>" ;
```

------

## Attributes, Defaults, Definitions

Attributes can be specified for Nodes (BU_), Messages (BO_), and Signals (SG_). The symbols can be pretty confusing, but most attributes have 3 key parts:

### Attributes

`BA_ "<AttributeName>" [BU_|BO_|SG_] [Node|CAN-ID] [SignalName] <AttributeValue>;`

[BA_]: The Attribute. Specifies type, NodeName/CAN-ID/SignalName, and value(s).

### Attribute Definition

`BA_DEF_ [BU_|BO_|SG_] "<AttributeName>" <DataType> [Config];`  

[BA_DEF_]: Attribute Definition. Specifies the type `(BU_|BO_|SG_)`, name, data type, and value configuration.

DataType | Description         | Config format
---------|---------------------|----------------
INT      | integer             | `<min> <max>`
FLOAT    | floating point      | `<min> <max>`
STRING   | string              |
ENUM     | enumeration         | `"<Value0>","<Value1>"...`

### Default Definition

`BA_DEF_DEF_ "<AttributeName>" ["]<DefaultValue>["];`

[BA_DEF_DEF]: Attribute Default Definition. Specifies the default value for the attribute if none is given.

## Message Attributes

Attribute Name | Definition | Default Value
---------------|------------|---------
VFrameFormat | ```BA_DEF_ BO_  "VFrameFormat" ENUM  "StandardCAN","ExtendedCAN","StandardFD","ExtendedFD";``` | ```BA_DEF_DEF_ "VFrameFormat" "StandardCAN";```
SystemMessageLongSymbol | ```BA_DEF_ BO_ "SystemMessageLongSymbol" STRING;``` | ```BA_DEF_DEF_ "SystemMessageLongSymbol";```
GenMsgCycleTime | ```BA_DEF_ BO_  "GenMsgCycleTime" INT 0 10000;``` | ```BA_DEF_DEF_  "GenMsgCycleTime" 0;```
GenMsgStartDelayTime | ```BA_DEF_ BO_  "GenMsgStartDelayTime" INT <min=0> <max=10000>;``` | ```BA_DEF_DEF_  "GenMsgStartDelayTime" 0;```
GenMsgDelayTime | ```BA_DEF_ BO_  "GenMsgDelayTime" INT <min=0> <max=10000>;``` | ```BA_DEF_DEF_  "GenMsgDelayTime" 0;```
GenMsgSendType | ```BA_DEF_ BO_  "GenMsgSendType" ENUM "cyclic","triggered","cyclicAndTriggered","none";``` | ```BA_DEF_DEF_ "GenMsgSendType" "none";```

<!-- Supported types:

* cyclic  
* triggered  
* cyclicIfActive  
* cyclicAndTriggered  
* cyclicIfActiveAndTriggered  
* none   -->

------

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

------

## More Information

This document doesn't claim to specify the complete [Vector DBC standard](http://vector.com/vi_candb_en.html). This is a perpetual work-in-progress, and we encourage you to make any contributions you can to help this project stay alive.

> All of this info is freely available on the internet, I've simply assembled some relevant topics and pushed it to GitHub.

_Maintained by [Nicholas Berlette](https://berlette.com) on [github.com](https://github.com/nberlette/canbus)_

------

## Acknowledgements

* [CANpy Original DBC Specification](https://github.com/stefanhoelzl/CANpy/blob/master/docs/DBC_Specification.md)
* [PiSnoop DBC Help](http://pisnoop.s3.amazonaws.com/snoop_help_dbc.htm)
* [CAN Format for VBOXII and PRO v4](http://www.racelogic.co.uk/_downloads/vbox/Application_Notes/CAN%20Format%20for%20VBOXII%20and%20PRO%20v4.pdf) (pdf)
* [J1939 DBC from Haskell.org](https://hackage.haskell.org/package/ecu-0.0.8/src/src/j1939_utf8.dbc) (dbc)
* [CANtool Manual](http://www.ingenieurbuerobecker.de/downloads/CANtool_Manual.pdf) (pdf)
