The [Underscore Protocol](https://github.com/uprtcl/spec)(_Prtcl) is a simple set of rules for creating and linking platform-agnostic evolving data entities. This repo contains tools to help develop _Prtcl-compatible frontend web-applications.

There are different ways to make your application _Prtcl-compatible, each unlocking different features and with different levels of impact on your app structure. 

Listed from the lowest to the highest impact, the typical ways to integrate _Prtcl in your app are:

1. **Create Evees:** adopt the _Prtcl data structures (`Perspective`, `Commit` and `Data`) and their canonical hashing rules to create and store your app objects. Then make your backend a read-only _Prtcl Service Provider: you just need `get` and `getHead()` methods.

     `js-uprtcl` provides functions for creating standard objects and their hashes/ids.

     With this, you enable other _Prtcl-compatible apps to reference your objects (similar to a standard API) and to create new perspectives of them without losing the link with their origin.

2. **Consume Evees:** use Evees compatible with a commonly used data structure like `GenericPost`. 

    - show and create new perspectives of Evees that were created in other apps.
    - merge externally created perspectives of Evees into those controlled by your app.

    `js-uprtcl` provides service provider classes to connect with different platforms (ETH, IPFS, OrbitDB, Holochain, CollectiveOne,...), and cortex modules to render and merge commonly used data structures.

3. **Create new types of Evees:** open your data structure to be used at full in other _prtcl-compatible applications by creating a custom cortex module for them and publishing the module in the _Prtcl Module Repository.

4.
