# VAL_ Values
Essentially a basic Key-Value map for Signal data. 

Allows DBC interpreters to output human-readable strings for raw Signal values. 

## Syntax
> Usually positioned at the bottom of the document, adjacent to [Attributes](BA_-Attributes.md)
```perl6
VAL_ <CAN-ID> <Signal>  <IntKey> "<StrVal>"  <IntKey_2> "<StrVal_2>";
```
- `<CAN-ID>`: Parent Message's CAN-ID (in decimal)
- `<Signal>`: Corresponding Signal's Mnemonic Name (see [Signals](SG_-Signals.md))
- `<IntKey>`: Integer "Key" (decimal)
- `<StrVal>`: String "Value"

## Examples
```perl6
VAL_ 123 GearSelector  0 "P" 1 "R" 2 "N" 3 "D" ;
```
> Translation: If `GearSelector` = `0`, current gear is **P**. If `1` then gear is **R**, etc.
```perl6
VAL_ 456 HandbrakeStatus  0 "Disengaged" 1 "Engaged" ;
```
```perl6
VAL_ 789 HeadlightStatus  0 "Off" 1 "On" ;
```

