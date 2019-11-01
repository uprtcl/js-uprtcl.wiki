Now is the time to use the power of modules!

[Cortex modules](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_cortex.cortexmodule.html) are groups of patterns, lenses and services that work together to provide a specific functionality. This way, we build new applications just by configuring and combining different modules together.

Let's configure the [documentsModule](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_documents.html#documentsmodule) with our previously defined `discoverableDocs`:

```ts
import { documentsModule } from '@uprtcl/documents';

//...code from the previous step

const docs = documentsModule([
  discoverableDocs,
  // And here we could put other documents providers if we wanted to go to different-backends
]);
```

> Each module requires a different kind of configuration, defined by its developer. Refer to their documentation to learn about their configuration options and how to initialize them. 

But wait! Any Cortex module also depends on three modules to work: the [discovery module](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html#discoverymodule), the [patterns module](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_cortex.patternsmodule.html) and the [lenses module](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html#lensesmodule). These provide the infrastructure for the documents module components to work. Let's also add the `redux` basic modules to support this specific implementation of the `lensesModule`.

```ts
import { ReduxStoreModule } from '@uprtcl/micro-orchestrator';
import { discoveryModule, lensesModule, PatternsModule, entitiesReducerModule } from '@uprtcl/cortex';

const discovery = discoveryModule();
const entitiesReducerModule = entitiesReduxModule();
const lenses = lensesModule();
```

That's it... Though our modules don't do anything yet. Let's gently proceed to [6 - Loading modules with micro-orchestrator](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-6:-Loading-modules-with-micro-orchestrator) to learn how to load our powerful modules.