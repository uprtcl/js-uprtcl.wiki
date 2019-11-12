[MicroOrchestrator](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_micro_orchestrator.microorchestrator.html) is a very thin class that manages the dependencies between modules, and ensures that a module is not loaded more than once, even if we load modules later in the application runtime. It is the recommended way to use all the tools and libraries, although they can be used without it.

Let's instantiate it!

```ts
import { MicroOrchestrator } from '@uprtcl/micro-orchestrator';

const orchestrator = new MicroOrchestrator();
```

> It is recommended to have only one instance of the `micro-orchestrator` in your application as close as the root of your application as possible, to avoid conflicts between different instances and to have in one place all the modules and their configuration.

That was easy! Now for the fun part, let's load all our modules together.

```ts
import {
  PatternTypes,
  DiscoveryTypes,
  EntitiesTypes,
  LensesTypes,
  EntitiesReduxModule
} from '@uprtcl/cortex';
import { ReduxTypes, ReduxStoreModule } from '@uprtcl/micro-orchestrator';

await orchestrator.loadModules(
  { id: ReduxTypes.Module, module: ReduxStoreModule },
  { id: EntitiesTypes.Module, module: EntitiesReduxModule },
  { id: PatternTypes.Module, module: PatternsModule },
  { id: DiscoveryTypes.Module, module: discovery },
  {
    id: LensesTypes.Module,
    module: lenses
  },
  { id: DocumentsTypes.Module, module: documents }
);
```

In order to allow the swap of one module for another of its own kind, we need to include their ID. This way, in the future anyone could build their own version of the `DiscoveryModule` (with the same interface but changing its behaviour) and all other modules would still work.

> Under the hood, `MicroOrchestrator` is maintaining an [InversifyJS](https://github.com/inversify/InversifyJS) container to manage all dependencies. It's accessible as `microorchestrator.container` and exposes all the `InversifyJS` API to app developers.

Almost there! Now all we need to do is gather the results of our hard work at [6 - Displaying an entity](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-6:-Displaying-an-entity).
