# `BU_:` Board Units

Also known as Nodes, ECUs, Transmitters/Receivers, Producers/Consumers, etc.

> Usually a good idea to have `Vector__XXX` somewhere in the list, as a fallback Receiver Node.

## Syntax

```perl6
BU_: <NodeNames>
```
> `<NodeNames>`: list of string literals (no quotes), separated by whitespace

## Example

```perl6
BU_: ABS DME DSC EKP KOMBI Vector__XXX
```