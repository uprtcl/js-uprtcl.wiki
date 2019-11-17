Here we will expand the example of [Step 1]() to include the `Evees` Cortex Module and configure it to connect with an Ethereum/IPFS Evees Provider. 

```ts
import { documentsModule } from '@uprtcl/documents';
import { IpfsConnection } from '@uprtcl/connections';
import { DocumentsIpfs } from '@uprtcl/documents';
import { MicroOrchestrator } from '@uprtcl/micro-orchestrator';

/* Documents Service Provider */
const ipfsConnection = new IpfsConnection({
    host: 'ipfs.infura.io',
    port: 5001,
    protocol: 'https'
  });

const documentsProvider = new DocumentsIpfs(ipfsConnection);
const docs = documentsModule([{ service: documentsProvider }]);

/* Ethereum Evees Provider */
const ethConnection = new EthereumConnection({ provider: 'ws://localhost:8545' });

const eveesProvider<> = new EveesEthereum(ethConnection, ipfsConnection);
const evees = eveesModule([{ service: ethEvees }]);

const orchestrator = new MicroOrchestrator();

await orchestrator.loadModules(
  { id: DocumentsTypes.Module, module: documents },
  { id: EveesTypes.Module, module: evees },
);
```

The diagram belows shows how the `loadModules()` function fills the `MicroOrchestrator` container with the Patterns, Service Providers and support modules, and registers the Custom Elements. Compared with the previous step, this time the `Evees` Pattern and Service Provicer are added.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vR-Wrocsydl38FoAByP5_iwccVRi6Kv4nHWv1l0WztDqZH_tBqFY1Jf5A11dIR-bag8CpwYahQ4DL70/pub?w=852&amp;h=470">

And here is how our application would create an `Evee` TextNode whose content can evolve.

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
    /* Its now possible to get any dependency from the MicroOrchestrator container. */
    this.textNodePattern = this.request(DocumentsTypes.TextNodePattern);
    this.perspectivePattern = this.request(EveesTypes.PerspectivePattern);
  }

  async firstUpdated() {
    // create a text node on t
    this.textNode = await this.textNodePattern.create(
      { text: 'hello world' }
    );
    this.perspective = await this.perspectivePattern.create(
        { dataId: this.textNode.id }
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

## [Proceed to Step 2!]()







