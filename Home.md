# CAN Wiki

## Table of Contents

1. [`VERSION`](./Version)
2. [`NS_:` New Symbols](./New-Symbols)
3. [`BU_:` Board Units](./Board-Units)
   - [Syntax](./Board-Units#syntax)
   - [Examples](./Board-Units#examples)
4. [`BO_:` Messages](./Messages)
   - [Syntax](./Messages#syntax)
   - [Attributes](./Messages#attributes)
   - [Examples](./Messages#examples)
5. [`SG_:` Signals](./Signals)
   - [Syntax](./Signals#syntax)
   - [Multiplexers](./Signals#multiplexers)
   - [Attributes](./Signals#attributes)
6. [`BA_:` Attributes](./Attributes)
   - [Syntax](./Attributes#syntax)
   - [Definitions](./Attributes#attribute-definitions-badef)
   - [Defaults](./Attributes#attribute-defaults-badefdef)
7. [`CM_:` Comments](./Comments)
   - [Syntax](./Comments#syntax-global)
   - [Syntax (scoped)](./Comments#syntax-scoped)
   - [Board Units](./Comments#board-unitboard-unitsmd)
   - [Messages](./Comments#messagemessagesmd)
   - [Signals](./Comments#signalsignalsmd)
8. [`VAL_:` Values](./Values)
   - [Syntax](./Values#syntax)
   - [Examples](./Values#examples)

## Resources

- [Boilerplate Template](/nberlette/canbus/wiki/Boilerplate-Template)

## More Information

This document doesn't claim to specify the complete [Vector DBC standard](http://vector.com/vi_candb_en.html). This is a perpetual work-in-progress, and you're encouraged to make any contributions you can to help this project stay alive.

All of this info is freely available on the internet, I've simply assembled some relevant topics and pushed it to GitHub.

---  

## Acknowledgements

- [CANpy Original DBC Specification](https://github.com/stefanhoelzl/CANpy/blob/master/docs/DBC_Specification.md)
- [PiSnoop DBC Help](http://pisnoop.s3.amazonaws.com/snoop_help_dbc.htm)
- [CAN Format for VBOXII and PRO v4](http://www.racelogic.co.uk/_downloads/vbox/Application_Notes/CAN%20Format%20for%20VBOXII%20and%20PRO%20v4.pdf) (pdf)
- [J1939 DBC from Haskell.org](https://hackage.haskell.org/package/ecu-0.0.8/src/src/j1939_utf8.dbc) (dbc)
- [CANtool Manual](http://www.ingenieurbuerobecker.de/downloads/CANtool_Manual.pdf) (pdf)
