Here we will import the `Documents` Cortex Module and configure it to connect with an IPFS Document Provider. 

First install the Uprtcl packages needed

```
npm install @uprtcl/micro-orchestrator @uprtcl/cortex @uprtcl/common @uprtcl/documents
```

Then create an initialization file as follows:

```ts
import { documentsModule } from '@uprtcl/documents';
import { IpfsConnection } from '@uprtcl/connections';
import { DocumentsIpfs } from '@uprtcl/documents';
import { MicroOrchestrator } from '@uprtcl/micro-orchestrator';

const ipfsConnection = new IpfsConnection({
    host: 'ipfs.infura.io',
    port: 5001,
    protocol: 'https'
  });

const documentsProvider = new DocumentsIpfs(ipfsConnection);
const docs = documentsModule([{ service: documentsProvider }]);

const orchestrator = new MicroOrchestrator();

await orchestrator.loadModules(
  { id: DocumentsTypes.Module, module: documents }
);
```

The diagram belows shows how the `loadModules()` function fills the `MicroOrchestrator` container with the Patterns, Service Providers and support modules, and registers the Custom Elements.

> Under the hood, `MicroOrchestrator` is maintaining an [InversifyJS](https://github.com/inversify/InversifyJS) container to manage all dependencies. It's accessible as `microorchestrator.container` and exposes all the `InversifyJS` API to app developers.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vRJ-mNCLWjsoDst-eJpINVOvytXxF4ebiip-jJkkxWSVGvjGhlLt-VFk6sDBQggGHB7K8NdmQ6OpZSR/pub?w=852&amp;h=470">

Once all modules are loaded, these dependencies and web-components become available to be used in our application. 

It's now possible to create a Document (as a `TextNode`) and render it using the `<cortex-entity>` rendering engine.

```ts
import { LitElement, html } from 'lit-element';
import { moduleConnect } from '@uprtcl/micro-orchestrator';
import { DocumentsTypes } from '@uprtcl/documents';

/* This is LitElement web-component, the `moduleConnect function
injects the MicroOrchestrator request() function.`*/
export class SimpleEditor extends moduleConnect(LitElement) {
  
  @property()
  textNode: <Hashed<TextNode>>;

  co
  nstructor() {
    super();
    /* Its now possible to get any dependency from the MicroOrchestrator container. */
    this.textNodePattern = this.request(DocumentsTypes.TextNodePattern);
  }

  async firstUpdated() {
    // create a text node on t
    this.textNode = await this.textNodePattern.create(
      { text: 'hello world' }
    );
  }

  render() {
    return html`
      ${this.textNode
        ? html`
          <module-container>
            <cortex-entity .hash=${this.textNode.id}></cortex-entity>
          </module-container>
          `
        : html`
            Loading...
          `}
    `;
  }
}
```

The `<cortex-entity>` must be placed inside a `<module-container>` to have access to the Micro-Orchestrator dependencies. Here is what the `<cortex-entity>` engine would do in this example:

It takes the input hash and, because there is only one service provider installed, asks that provider for that object. It receives an entity (data object) that matches the `TextNode` pattern and, thus, it knows that the `<text-node>` lense can render that object. It thus render a `<text-node>` web-component.

Here is how the DOM looks after the `<cortex-entity>` engine does all its work:

```html
<simple-editor>
  <module-container>
    <cortex-entity .hash=${this.textNode.id}>
      <text-node data="{ text: 'hello world' }">
        <div>
          <p>hello world</p>
        </div>
      </text-node>
    </cortex-entity>
  </module-container>
</simple-editor>
```

`TextNode` objects are content addressable, and, thus, they can't be updated. In the next step we will create an `Evee` whose content is a `TextNode`.

## [Proceed to Step 2!]()







