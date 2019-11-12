Until now, we have worked hard to display a document in a page. But wait! With our `documentsProvider`, we can only create and retrieve documents, but we can't update them! 

Most of applications will require its content to be updated, even when that content is stored as content-addressable objects. 

The _Prtcl is aimed to provide generic version control to any kind of content-addressable data. Not only we will be able to create new versions of the same document, but we will be also able to create our own perspective of it.

Let's include the _Prtcl Cortex module in our editor app. For that, we will have to instantiate the Evees service provider [EveesEthereum](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_common.eveesethereum.html). 

```ts
import { EveesEthereum, eveesModule, } from '@uprtcl/evees';

... previously defined ipfsConnectoin

const ethConnection = new EthereumConnection({ provider: 'ws://localhost:8545' });

const eveesProvider = new EveesEthereum(ethConnection, ipfsConnection);

const evees = eveesModule([{ service: eveesProvider }]);

await orchestrator.loadModules({
  id: EveesTypes.Module,
  module: evees
});
```

Now, let's extend the way in which we created the document inside the app:

```ts
const createdDocumentId = await documentsProvider.createTextNode({
  text: 'Hi!',
  type: TextType.Paragraph,
  links: []
});

const perspectivePattern = orchestrator.container.get(EveesTypes.PerspectivePattern);

const createdPerspective = await perspectivePattern.create({dataId: createdDocumentId});

document.getElementById('root-entity').hash = createdPerspective.id;
```

You can see the result of the process up until now in the [simple-editor demo](https://github.com/uprtcl/js-uprtcl/tree/develop/demos/simple-editor).

Great! You can start experimenting now with all the tools. If you want to know how to connect and interact with multiple backends, proceed to [9 - Adding multiple backends](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-9:-Adding-multiple-backends). 
