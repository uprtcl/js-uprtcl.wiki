These are the steps needed to create a new simple text editor:

## Install the dependencies:

```bash
npm i @uprtcl/common @uprtcl/documents
```

## Create and configure the modules

In a javascript file, create and configure the following modules:

```javascript
import { entitiesReduxModule, discoveryModule, PatternsModule } from '@uprtcl/cortex';
import { uprtclModule } from '@uprtcl/common';
import { documentsModule } from '@uprtcl/documents';

const entitiesReducerModule = entitiesReduxModule();
const uprtcl = uprtclModule([]);
const documents = documentsModule([]);
const discovery = discoveryModule();

```

## Create a `micro-orchestrator` instance and load the modules in it.

```javascript
import { StoreModule, ReduxTypes } from '@uprtcl/micro-orchestrator';
import { PatternTypes, EntitiesTypes, PatternsModule, LensesModule, LensesTypes, DiscoveryTypes } from '@uprtcl/cortex';
import { UprtclTypes } from '@uprtcl/common';
import { DocumentsTypes } from '@uprtcl/documents';

const orchestrator = new MicroOrchestrator();

await orchestrator.loadModules(
  { id: ReduxTypes.Module, module: StoreModule },
  { id: EntitiesTypes.Module, module: entitiesReducerModule },
  { id: PatternTypes.Module, module: PatternsModule },
  { id: DiscoveryTypes.Module, module: discovery },
  { id: LensesTypes.Module, module: LensesModule },
  { id: UprtclTypes.Module, module: uprtcl },
  { id: DocumentsTypes.Module, module: documents }
);

// Now the modules are instantiated and we can use them
```

## Create a `simple-editor` element with this code (if you're using LitElement):

```javascript
import { LitElement, html } from 'lit-element';
import { moduleConnect } from '@uprtcl/micro-orchestrator';
import { UprtclTypes } from '@uprtcl/common';
import { DocumentsTypes } from '@uprtcl/documents';

export class SimpleEditor extends moduleConnect(LitElement) {
  static get properties() {
    return {
      rootHash: { type: String }
    };
  }

  constructor() {
    super();
    this.perspectivePattern = this.request(UprtclTypes.PerspectivePattern);
    this.textNodePattern = this.request(DocumentsTypes.TextNodePattern);
  }

  async firstUpdated() {
    if (window.location.href.includes('?id=')) {
      this.rootHash = window.location.href.split('id=')[1];
    } else {
      const hashed = await this.textNodePattern.create();
      const perspective = await this.perspectivePattern.create({ dataId: hashed.id });
      this.rootHash = perspective.id;
    }
  }

  render() {
    return html`
      ${this.rootHash
        ? html`
            <cortex-pattern .hash=${this.rootHash}></cortex-pattern>
          `
        : html`
            Loading...
          `}
    `;
  }
}
```

## In the HTML of the page, add the `simple-editor` element inside the `module-container` element.

```html
<module-container>
  <simple-editor />
</module-container>
```