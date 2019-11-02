Until now, we have worked hard to display a document in a page. But wait! With our `documentsProvider`, we can only create and retrieve documents, but we can't update them! 

Most of applications will require its content to be updated, even when that content is stored as content-addressable objects. 

The _Prtcl is aimed to provide generic version control to any kind of content-addressable data.

Let's include the _Prtcl Cortex module in our editor app. For that, we will have to instantiate the _Prtcl service provider [UprtclEthereum](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_common.uprtclethereum.html). 

```ts
const uprtclProvider = new UprtclEthereum('ws://localhost:8545', {
  host: 'ipfs.infura.io',
  port: 5001,
  protocol: 'https'
});

const discoverableUprtcl = { service: uprtclProvider, knownSources: knownSources };

const uprtcl = uprtclModule([discoverableUprtcl]);

await orchestrator.loadModules(uprtcl);
```

As we did with the `documentsProvider`, we need to add a `KnownSourcesService` alongside it.

