# `BA_:` Attributes

Attributes can be specified for Nodes (BU_), Messages (BO_), and Signals (SG_). While the symbols are somewhat ambiguous, most attributes have 3 key parts:

### Syntax

```
BA_ "<AttributeName>" [BU_|BO_|SG_] [Node|CAN-ID] [SignalName] <AttributeValue>;
```

`BA_`: The Attribute. Specifies type, NodeName/CAN-ID/SignalName, and value(s). 
- `AttributeName` must have a corresponding definition to be considered valid (see below)

### Definitions

```
BA_DEF_ [BU_|BO_|SG_] "<AttributeName>" <DataType> [Config];
```

`BA_DEF_`: Attribute Definition. Specifies the type `(BU_|BO_|SG_)`, name, data type, and value configuration.

DataType | Description         | Config format
---------|---------------------|----------------
INT      | integer             | `<min> <max>`
FLOAT    | floating point      | `<min> <max>`
STRING   | string              |
ENUM     | enumeration         | `"<Value0>","<Value1>"...`

### Defaults

```
BA_DEF_DEF_ "<AttributeName>" ["]<DefaultValue>["];
```

`BA_DEF_DEF_`: Attribute Default Definition. Specifies the default value for the attribute if none is given.

-----

## Message Attributes

These are commonly used Message Attributes, which are widely accepted by industry software.

Attribute Name | Definition | Default Value
---------------|------------|---------
VFrameFormat | ```BA_DEF_ BO_  "VFrameFormat" ENUM  "StandardCAN","ExtendedCAN","StandardFD","ExtendedFD";``` | ```BA_DEF_DEF_ "VFrameFormat" "StandardCAN";```
SystemMessageLongSymbol | ```BA_DEF_ BO_ "SystemMessageLongSymbol" STRING;``` | ```BA_DEF_DEF_ "SystemMessageLongSymbol";```
GenMsgCycleTime | ```BA_DEF_ BO_  "GenMsgCycleTime" INT 0 10000;``` | ```BA_DEF_DEF_  "GenMsgCycleTime" 0;```
GenMsgStartDelayTime | ```BA_DEF_ BO_  "GenMsgStartDelayTime" INT <min=0> <max=10000>;``` | ```BA_DEF_DEF_  "GenMsgStartDelayTime" 0;```
GenMsgDelayTime | ```BA_DEF_ BO_  "GenMsgDelayTime" INT <min=0> <max=10000>;``` | ```BA_DEF_DEF_  "GenMsgDelayTime" 0;```
GenMsgSendType | ```BA_DEF_ BO_  "GenMsgSendType" ENUM "cyclic","triggered","cyclicAndTriggered","none";``` | ```BA_DEF_DEF_ "GenMsgSendType" "none";```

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