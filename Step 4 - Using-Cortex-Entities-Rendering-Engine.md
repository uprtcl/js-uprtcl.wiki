Here we will expand the example of [Step 3]() by adding `Tasks` a new type of object different from `TextNode`. More importantly, we will show how to use the `<cortext-entity>` dynamic render engine to display both `Tasks` and `TextNode`.  

The `<cortex-entity>` web-component is dynamic render engine that groups all the functionalites of the Cortex Framework. This includes discovering the object data from multiple sources, matching registered patterns to the data and selecting compatible web-components to render the object .

By using `<cortex-entity>` instead of using a static one like `<text-node>` or `<uprtcl-evee>`, app developers are making their app capable of rendering content to which it was not originally designed to.


```ts
TBD
```

And here is how our application would create a simple document editor whose content can be `TextNodes` or `Tasks`.

```ts
  TBD
  }

  render() {
    return html`
      ${this.textNode
        ? html`
          ${this.textNode.object.links.map(hash => html`
            <cortex-entity .hash=${hash} context="document"></cortex-entity>
          `)}           
        `
        : html`
            Loading...
          `}
    `;
  }
}
``` 






