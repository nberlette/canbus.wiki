# Table of Contents

1. [`VERSION`][url-wiki-version]
2. [`NS_:` New Symbols][url-wiki-ns]
3. [`BU_:` Board Units][url-wiki-bu]
   - [Syntax](./Board-Units.md#syntax)
   - [Examples](./Board-Units.md#examples)
4. [`BO_:` Messages][url-wiki-bo]
   - [Syntax](./Messages.md#syntax)
   - [Attributes](./Messages.md#attributes)
   - [Examples](./Messages.md#examples)
5. [`SG_:` Signals][url-wiki-sg]
   - [Syntax](./Signals.md#syntax)
   - [Multiplexers](./Signals.md#multiplexers)
   - [Attributes](./Signals.md#attributes)
6. [`BA_:` Attributes][url-wiki-ba]
   - [Syntax](./Attributes.md#syntax)
   - [Definitions](./Attributes.md#attribute-definitions-badef)
   - [Defaults](./Attributes.md#attribute-defaults-badefdef)
7. [`CM_:` Comments][url-wiki-cm]
   - [Syntax](./Comments.md#syntax-global)
   - [Syntax (scoped)](./Comments.md#syntax-scoped)
   - [Board Units](./Comments.md#board-unitboard-unitsmd)
   - [Messages](./Comments.md#messagemessagesmd)
   - [Signals](./Comments.md#signalsignalsmd)
8. [`VAL_:` Values][url-wiki-val]
   - [Syntax](./Values.md#syntax)
   - [Examples](./Values.md#examples)

---

[![DBC Boilerplate Template][badge-dbc-boilerplate]][url-wiki-boilerplate]
[![J1939 DBC][badge-dbc-j1939]][url-dbc-j1939] [![BMW-E90.dbc][badge-dbc-e90]][url-dbc-e90] [![BMW-E39.dbc][badge-dbc-e39]][url-dbc-e39]  
[![Acknowledgements][badge-ack]][url-wiki-ack] [![MIT License][badge-license]][url-wiki-license]

[badge-dbc-boilerplate]: https://img.shields.io/badge/Boilerplate-Template.dbc-red.svg
[badge-dbc-j1939]: https://img.shields.io/badge/-J1939-gray.svg

[badge-dbc-e90]: https://img.shields.io/badge/-BMW E90-blue.svg
[badge-dbc-e39]: https://img.shields.io/badge/-BMW E39-8dddff.svg
[badge-ack]: https://img.shields.io/badge/-Acknowledgements-gray.svg
[badge-license]: https://img.shields.io/badge/-MIT License-gray
[url-wiki-boilerplate]: https://github.com/nberlette/canbus/wiki/Boilerplate-Template
[url-wiki]: https://github.com/nberlette/canbus/wiki
[url-wiki-version]: https://github.com/nberlette/canbus/wiki/Version
[url-wiki-ns]: https://github.com/nberlette/canbus/wiki/New-Symbols
[url-wiki-bu]: https://github.com/nberlette/canbus/wiki/Board-Units
[url-wiki-bo]: https://github.com/nberlette/canbus/wiki/Messages
[url-wiki-sg]: https://github.com/nberlette/canbus/wiki/Signals
[url-wiki-mul]: https://github.com/nberlette/canbus/wiki/Multiplexers
[url-wiki-ba]: https://github.com/nberlette/canbus/wiki/Attributes
[url-wiki-cm]: https://github.com/nberlette/canbus/wiki/Comments
[url-wiki-val]: https://github.com/nberlette/canbus/wiki/Values
[url-wiki-ack]: https://github.com/nberlette/canbus/wiki/Acknowledgements
[url-wiki-license]: https://github.com/nberlette/canbus/raw/main/license.md
[url-dbc-e90]: https://github.com/nberlette/canbus/raw/main/dbc/bmw-e90.dbc
[url-dbc-e39]: https://github.com/nberlette/canbus/raw/main/dbc/bmw-e39.dbc
[url-dbc-j1939]: https://github.com/nberlette/canbus/raw/main/dbc/j1939.dbc
[url-dbc-obd2]: https://github.com/nberlette/canbus/raw/main/dbc/obd2.dbc
[url-dbc-boilerplate]: https://github.com/nberlette/canbus/raw/main/dbc/boilerplate.dbc
