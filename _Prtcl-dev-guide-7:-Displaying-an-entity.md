In your `index.html`, let's include these elements inside your body: 

```html
<module-container>
    <cortex-entity id="root-entity"></cortex-entity>
</module-container>
```

The `module-container` element serves to access any dependency stored in the `MicroOrchestrator` from any element defined inside its structure.

And (more importantly) the `cortex-entity` element serves to fetch and render any kind of content-addressable object from its hash, using all the modules you have loaded in your application.

Now, let's create a `text-node` using our `documentsProvider`:

```ts
const createdDocument = await documentsProvider.createTextNode({
  text: 'Hi!',
  type: TextType.Paragraph,
  links: []
});

document.getElementById('root-entity').hash = createdDocument.id;
```

And that's it! If you load your project in a browser, you should see your text rendered.
