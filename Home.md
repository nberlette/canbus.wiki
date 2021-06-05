# DBC Specification

See the table of contents in the sidebar for information on syntax, examples, and definitions.

Here's a plain boilerplate you can use as a starting point for new documents.

## Boilerplate

```
VERSION ""

NS_ : 
	NS_DESC_
	BO_TX_BU_
	BA_DEF_DEF_
	BA_DEF_
	BA_
	CM_
	VAL_
	VAL_TABLE_
	SGTYPE_
	SGTYPE_VAL_
	SG_MUL_VAL_
	SIG_VALTYPE_
	SIGTYPE_VALTYPE_
	SIG_GROUP_
	CAT_DEF_
	CAT_
	FILTER
	EV_DATA_
	ENVVAR_DATA_
	SIG_TYPE_REF_
	BA_REL_
	BA_SGTYPE_
	BA_DEF_REL_
	BA_DEF_SGTYPE_
	BA_DEF_DEF_REL_
	BU_SG_REL_
	BU_EV_REL_
	BU_BO_REL_

BS_: 

BU_: Vector__XXX

CM_ "DBC Specification Boilerplate" ;

BO_ 123 MessageName: 8 Vector__XXX
 SG_ Signal001 : 0|1@1+ (1,0) [0|1] "" Vector__XXX

VAL_ 123 Signal001  0 "Disabled"  1 "Enabled" ;

CM_ BO_  123  "Message Comment" ;
CM_  SG_ 123  Signal001 "Signal Comment" ;

BA_DEF_ BO_  "VFrameFormat" ENUM  "StandardCAN","ExtendedCAN","StandardFD","ExtendedFD","J1939PG";
BA_DEF_DEF_  "VFrameFormat" "StandardCAN" ;

BA_DEF_ BO_  "SystemMessageLongSymbol" STRING ;
BA_DEF_DEF_  "SystemMessageLongSymbol" "";

BA_DEF_ SG_  "SystemSignalLongSymbol" STRING ;
BA_DEF_DEF_  "SystemSignalLongSymbol" "";
```

------

## More Information

> This document doesn't claim to specify the complete [Vector DBC standard](http://vector.com/vi_candb_en.html). This is a perpetual work-in-progress, and you're encouraged to make any contributions you can to help this project stay alive.

> All of this info is freely available on the internet, I've simply assembled some relevant topics and pushed it to GitHub.