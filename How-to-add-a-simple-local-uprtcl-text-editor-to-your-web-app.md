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