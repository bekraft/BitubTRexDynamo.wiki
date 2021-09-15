# About TRex Dynamo Plugin

TRex is a bundle of tooling libraries chaining the production, TRansformation, usage and EXport of IFC (Industry Foundation Classes) model exports. It currently wraps

- [Bitub TRex](https://github.com/bekraft/BitubTRex)
- [Xbim](https://github.com/xbimteam)
- and [Assimp](https://github.com/assimp/assimp)

to provide visual custom nodes nodes for IFC transformation and export.

## Installation requirements

TRex is a Dynamo plugin and requires Dynamo 2.12+.

**First**: Don't install BitubTRex via Dynamo package management. It doesn't work! Download a [released prebuilt package of TRex Dynamo](https://github.com/bekraft/BitubTRexDynamo/releases) from Github and unzip it into the Dynamo AppData roaming folder.

**Second**: TRex doesn't work with DynamoRevit due to some version conflicts on the logging backend. Use DynamoCore and DynamoSandbox!

[[See installation instructions|Installation]].

## Licenses

- [Dynamo TRex](https://github.com/bekraft/BitubTRexDynamo) and [TRex](https://github.com/bekraft/BitubTRex) are licensed under Apache-2.0 license.
- [Assimp Asset Importer](https://github.com/assimp/assimp) is licensed by Assimp License (3-clause BSD)
- [Xbim Framework](https://github.com/xbimteam) is licensed by CDDL-1.0 license.

