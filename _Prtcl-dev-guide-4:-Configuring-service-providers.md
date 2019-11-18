A service provider is a connection to any back-end (centralized or decentralized) that provides certain funcionalities to use in our modules.

[PEPO: I have combined the install, provider and microorchestator steps into one Step 1]

Each Cortex module offers an interface that the service providers for this module should implement. Let's look at [DocumentsProvider](https://uprtcl.github.io/js-uprtcl/interfaces/_uprtcl_documents.documentsprovider.html):

```ts
export interface DocumentsProvider extends Source {
  createTextNode(node: TextNode): Promise<string>;
}
```

> Note: most of service providers implement the [Source](https://uprtcl.github.io/js-uprtcl/interfaces/_uprtcl_cortex.source.html) interface. This standarization is necessary in order to support links to any kind of content-addressable object.

Any service that implements this interface will be able to interact with all the components inside [documentsModule](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_documents.html#documentsmodule).

Now, let's import the [DocumentsIpfs](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_documents.documentsipfs.html) provider and configure it:

```ts
import { IpfsConnection } from '@uprtcl/connections';
import { DocumentsIpfs } from '@uprtcl/documents';

  const ipfsConnection = new IpfsConnection({
    host: 'ipfs.infura.io',
    port: 5001,
    protocol: 'https'
  });

const documentsProvider = new DocumentsIpfs(ipfsConnection);
```

That's it! We now have a service that connects to Ipfs and is able to get and create documents. You can call its functions to create and get [TextNodes](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_documents.html#textnode):

```ts
import { TextType } from '@uprtcl/documents';

// Wait until the provider is ready
await documentsProvider.ready();

const createdDocumentId = await documentsProvider.createTextNode({
  text: '',
  type: TextType.Paragraph,
  links: []
});

const fetchedDocument = await documentsProvider.get(createdDocumentId);
console.log(fetchedDocument);
```

When you are done, you can proceed to [5 - Configuring modules](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-5:-Configuring-modules).
