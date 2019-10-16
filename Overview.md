This repo contains tools to help you integrate _Prtcl inside your app. 

There are two ways of integrating _Prtcl in your app and start working with Evees: 

1. Reusing/adapting existing open-source _prtcl-compatible web-components to your app.
2. Creating new web-components specific to your app structure.

### Drop-in web-components:

You can reuse or adapt _prtcl-compatible web-components in your app and let your users create, branch and reorganize the content from your app as Evees. This is a list of the web-components that (**will soon be**) available:

   - `GenericPost`: Bundles of text and images, similar to a Tweet or a Facebook post.
   - `SimpleEditor`: Simple editor to write blog-posts or documents that can scale. 
   - `KanbanBoard`: Kanban board to organize cards in columns.
   - `Calendar`: Calendar board to crate and display events.
   - `Drawer`: A drawer to organize and store Evees.

I this is a sample of how they might look like:
<p align="center">
  <img src="https://collectiveone-b1.s3.us-east-2.amazonaws.com/Web/Collage.png?t=1" width="800">
</p>

#### Drop in a Web 3.0 app

Integrating a _Prtcl web-component in a Web 3.0 application should be simpler since the data is stored on a decentralized storage solution (IPFS, SWARM, ...) and the user identity is given by its private key (or DID), instead of by the backend.

#### Drop in a Web 2.0 app

Integrating a _Prtcl web-component in a Web 2.0 application requires more work from the application developer in order to link the _Prtcl Evees with the rest of the app business logic.

- Use open-source code from _Prtcl to deploy on your backend a Service Provider. Then link it with the rest of your app (including authentication) using micro-services.

- Use a third-party server to store the Evees and interact with it instead of your backend. This works if your business logic can be decoupled from the Evees and it will require the users to be authenticated both with your backend and with the 'third-party' _Prtcl Service Provider.





The integration 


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
