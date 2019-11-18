Inside Cortex, there is a builtin mechanism that allows for different service providers to interact with one another, the [DiscoveryService](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_cortex.discoveryservice.html). That service is in charge of fecthing any content-addressable object from any of our configured service providers by its hash.

But to make it work, alongside any service provider you need to include an instance of a [KnownSourcesService](https://uprtcl.github.io/js-uprtcl/interfaces/_uprtcl_cortex.knownsourcesservice.html) to store where objects on other services provider live.

Let's add an instance of [KnownSourcesHolochain](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_connections.knownsourcesholochain.html) and create a [DiscoverableSource](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html#discoverablesource) for our `documentsProvider` of step 3.

```ts
import { KnownSourcesHolochain } from '@uprtcl/connections';

const knownSources = new KnownSourcesHolochain({
  host: 'ws://localhost:8888',
  instance: 'test-instance'
});

const discoverableDocs = {
  service: documentsProvider,
  knownSources: knownSources
};
```

To make it run, you need to run an instance of the `discovery` zome in from the [hc-uprtcl](https://github.com/uprtcl/hc-uprtcl) in your localhost.

If you want to known how the `DiscoveryService` works, read on. Otherwise, you can just proceed to [10 - Adding lens selection](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-10:-Adding-lens-selection).

## Advanced explanation of the `DiscoveryService`

[PEPO: I now realize that I have made the guide more of a tutorial, Maybe the concepts can be moved to the API documentation and referenced from the tutorial?]

The basic mechanic of the `DiscoveryService` is as follows: in our application, we have configured different service providers that store content addressable objects. From one service provider, I can store content with links to objects in other service provider, as long as I know where to look for it in the form of a service provider identifier.

At any point in time, when we fetch content-addressable objects from a service provider, we ask its associated `KnownSourcesService` for the location of the object's links to other content addressable objects. We store those "known sources" in an IndexDB table (by default), creating an index containing "where are the objects stored".

Later, when we want to update or create a content addressable object in a service provider, we get its links to other content addressable objects. Then, we add the known sources of those linked objects to the `KnownSourcesService` associated to that service provider.
