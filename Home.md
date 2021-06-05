# DBC Specification

## Document Structure

### Header
```
VERSION "<Number>"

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

BS_: [speed-kbit/s]
```

### Board Units

```
BU_: Node1 Node2 Node3 Node4
```

List of all Board Units in the Network. Also known as Nodes, ECUs, Transmitters/Receivers, Producers/Consumers, etc.

------

<!-- Supported types:

* cyclic  
* triggered  
* cyclicIfActive  
* cyclicAndTriggered  
* cyclicIfActiveAndTriggered  
* none   -->

------

## More Information

> This document doesn't claim to specify the complete [Vector DBC standard](http://vector.com/vi_candb_en.html). This is a perpetual work-in-progress, and you're encouraged to make any contributions you can to help this project stay alive.

> All of this info is freely available on the internet, I've simply assembled some relevant topics and pushed it to GitHub.