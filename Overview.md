This repo contains tools to help you integrate _Prtcl inside your app depending on your needs:

1. **Reuse drop-in web-components:** You can reuse or customize _prtcl-compatible web-components in your app to work with:
   - `GenericPosts`: Bundles of text and images similar to a Tweet or a Facebook post.
    <p align="center">
      <img src="https://collectiveone-b1.s3.us-east-2.amazonaws.com/Web/GenericPost.png" height="150">
    </p>
    
   
   - `SimpleEditor`: Simple editor to write blog-posts or documents that can scale. 

    <p align="center">
      <img src="https://collectiveone-b1.s3.us-east-2.amazonaws.com/Web/Simple+Editor.png?t=1" height="250">
    </p>

   - `KanbanBoard`: Kanban board to organize cards in columns.
    <p align="center">
      <img src="https://collectiveone-b1.s3.us-east-2.amazonaws.com/Web/Kanban+Board.png?t=1" height="300">
    </p>

   - `Calendar`: Calendar board to crate and display events.
   - `Organizer`: A drawer to organize and store Evees.
   
Web 3.0: Straightforward integration since the data is stored on a decentralized storage solution (IPFS, SWARM, ...) and the user identity is given by its private key (or DID).

Web 2.0: There are two options: 

- deploy a service provider for the Evees on your backend and link it with the rest of your app using micro-services.
- use a third party server to store the Evees.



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
