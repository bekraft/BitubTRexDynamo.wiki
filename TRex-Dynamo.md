# Welcome to TRex Dynamo

TRex is a bundle of tooling libraries chaining the production, TRansformation, usage and EXport of IFC (Industry Foundation Classes) model exports. It currently wraps

- [Bitub TRex](https://github.com/bekraft/BitubTRex)
- [Xbim](https://github.com/xbimteam)
- and [Assimp](https://github.com/assimp/assimp)

to provide visual custom nodes nodes for IFC transformation and export.

## Design use cases

While a lot of model authoring platforms for Building Information Modelling (BIM) provide IFC export, only few allow customization or even adaption of your own rules and requirements. Most are limited to customization of property sets and properties. The basic intention of TREX is to overcome those issues with the help of open source and to provide open access to the functionalities for model-post-production. Since most civil engineers and architects don't have programming skills (and no time to spend), the initial idea was to bundle complex functions into a visual workflow tooling like Dynamo. The adaption of toolchains is done visually and can be handled by engineers while the processing is hidden (but open sourced) in plugin libraries and is driven by software engineering concepts.

### Use case: IFC model placement adaption and axis alignment

### Use case: IFC model property set removal

### Use case: IFC model export for visualisation purposes

## Licenses

- [Dynamo TRex](https://github.com/bekraft/BitubTRexDynamo) and [TRex](https://github.com/bekraft/BitubTRex) are licensed under Apache-2.0 license.
- [Assimp Asset Importer](https://github.com/assimp/assimp) is licensed by Assimp License (3-clause BSD)
- [Xbim Framework](https://github.com/xbimteam) is licensed by CDDL-1.0 license.

# Installation with Dynamo
## Dynamo Sandbox

- Download Dynamo Sandbox from [DynamoBuilds.com](https://dynamobuilds.com/). Check the initial readme [README.md](https://github.com/bekraft/BitubTRexDynamo/blob/master/README.md) for supported Dynamo versions. If you download and extract ZIP packages of Dynamo, only use 7Zip for extraction. Don't use the built in support of MS. Otherwise some files may be locked by MS Windows system.

- Start Dynamo Sandbox (running ```DynamoSandbox.exe```). It will create required folders for the latter steps.
- Download a [release prebuilt package of TRex Dynamo](https://github.com/bekraft/BitubTRexDynamo/releases).
- Unpack the package to ```(UserDirectory)\\AppData\\Roaming\\Dynamo\\Dynamo Core\\(Dynamo Version)\\packages``` using the package name as contaiment folder.
- Restart Dynamo Sandbox
- You will find TRex within the toolbox lefthand
