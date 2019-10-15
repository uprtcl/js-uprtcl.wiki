The [Underscore Protocol](https://github.com/uprtcl/spec)(_Prtcl) is a simple set of rules for creating and linking platform-agnostic evolving data entities. This repo contains tools to help develop _Prtcl-compatible frontend web-applications.

There are different ways to make your application _Prtcl-compatible, each unlocking different features and with different levels of impact on your app structure. 

Listed from the lowest to the highest impact, the typical ways to integrate _Prtcl in your app are:

1. **Just work with Evees:** adopt the _Prtcl data structures (`Perspective`, `Commit` and `Data`) and their canonical hashing rules to create and store your app objects. Then make your backend a read-only _Prtcl Service Provider: you just need `get` and `getHead()` methods.

     `js-uprtcl` provides functions for creating standard objects and their hashes/ids.

     With this, you enable other _Prtcl-compatible apps to reference your objects (similar to a standard API) and to create new perspectives of them without losing the link with their origin.

2. **Consume Evees:** inject other service providers entity modules to your app frontend and

    - show other perspectives of an Evee that are available in other providers.
    - let users merge other perspectives into those controlled by your app.

    `js-uprtcl` provides service provider classes to connect with different platforms (ETH, IPFS, OrbitDB, Holochain, CollectiveOne,...), and web-components to explore other perspectives, showing their differences and merging them.

3. 

4.
