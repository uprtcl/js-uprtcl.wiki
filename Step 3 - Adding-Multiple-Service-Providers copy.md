Here we will expand the example of [Step 2]() to include the possibility of storing Document Evees in two Service Providers: the Ethereum/IPFS Evees Provider already configured, and a new Web Server HTTP Service Provider. 

Inside Cortex, there is a builtin mechanism that allows for different service providers to interact with one another, the [DiscoveryService](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_cortex.discoveryservice.html). That service is in charge of fecthing any content-addressable object from any of our configured service providers by its hash.

But to make it work, alongside any service provider you need to include an instance of a [KnownSourcesService](https://uprtcl.github.io/js-uprtcl/interfaces/_uprtcl_cortex.knownsourcesservice.html) to store where objects on other services provider live.


```ts
import { MicroOrchestrator } from '@uprtcl/micro-orchestrator';
import { IpfsConnection } from '@uprtcl/connections';
import { documentsModule, DocumentsIpfs, DocumentsHttp } from '@uprtcl/documents';
import { eveesModule, EveesEthereum, EveesHttp } from '@uprtcl/evees';

const ipfsConnection = new IpfsConnection({
  host: 'ipfs.infura.io', port: 5001, protocol: 'https' });
  
const httpConnection = new HttpConnection();
const ethConnection = new EthereumConnection({ provider: 'ws://localhost:8545' });

const httpDocuments = new DocumentsHttp(c1host, httpConnection);
const ipfsDocuments = new DocumentsIpfs(ipfsConnection);

const documents = documentsModule([
  { service: httpDocuments, knownSources: httpKnownSources },
  { service: ipfsDocuments, knownSources: httpKnownSources }
]);

const httpEvees = new EveesHttp(c1host, httpConnection);
const ethEvees = new EveesEthereum(ethConnection, ipfsConnection);

/* A known sources service is needed to keep track of the known locations 
of an object. */
const httpKnownSources = new KnownSourcesHttp(c1host, httpConnection);

const evees = eveesModule([
  { service: httpEvees, knownSources: httpKnownSources },
  { service: ethEvees, knownSources: httpKnownSources }
]);

const orchestrator = new MicroOrchestrator();

await orchestrator.loadModules(
  { id: DocumentsTypes.Module, module: documents },
  { id: EveesTypes.Module, module: evees },
);
```

The diagram belows shows how the `loadModules()` function fills the `MicroOrchestrator` container with the Patterns, Service Providers and support modules, and registers the Custom Elements. Compared with the previous step, this time the `Evees` Pattern, Service Provider and web-components are added.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vR-Wrocsydl38FoAByP5_iwccVRi6Kv4nHWv1l0WztDqZH_tBqFY1Jf5A11dIR-bag8CpwYahQ4DL70/pub?w=852&amp;h=470">

And here is how our application would create an `Evee` TextNode on an Http Service Provider, but whose content can evolve on an Ethereum Service Provider.

```ts
import { LitElement, html } from 'lit-element';
import { moduleConnect } from '@uprtcl/micro-orchestrator';
import { DocumentsTypes } from '@uprtcl/documents';

/* This is LitElement web-component, the `moduleConnect function
injects the MicroOrchestrator request() function.`*/
export class SimpleEditor extends moduleConnect(LitElement) {
  
  @property()
  textNode: <Hashed<TextNode>>;

  @property()
  perspective: <Hashed<Perspective>>;

  constructor() {
    super();
    this.textNodePattern = this.request(DocumentsTypes.TextNodePattern);
    this.perspectivePattern = this.request(EveesTypes.PerspectivePattern);
    
    /* Get the Http providers to be used as the default location for creating a TextNode or Evee. */
    this.httpDocProvider = this.requestAll(DocumentsTypes.DocumentsRemote)
    .find(provider => {
      const regexp = new RegExp('^http');
      return regexp.test(provider.service.uprtclProviderLocator);
    });
    this.httpEveesProvider = this.requestAll(EveesTypes.EveesRemote)
    .find(provider => {
      const regexp = new RegExp('^http');
      return regexp.test(provider.service.uprtclProviderLocator);
    });
  }

  async firstUpdated() {
    // Now you need to specify *where* you want to create the TextNode and Evee
    this.textNode = await this.textNodePattern.create(
      { text: 'hello world' },
      this.httpDocProvider.upl
    );
    this.perspective = await this.perspectivePattern.create(
        { dataId: this.textNode.id },
        this.httpEveesProvider.upl
    );
  }

  render() {
    return html`
      ${this.textNode
        ? html`
            <uprtcl-evee .id=${this.perspective.id}></uprtcl-evee>
          `
        : html`
            Loading...
          `}
    `;
  }
}
```

`TextNode` objects are content addressable, and, thus, they can't be updated. In the next step we will create an `Evee` whose content is a `TextNode`.

## [Proceed to Step 3!]()







