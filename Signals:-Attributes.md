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
