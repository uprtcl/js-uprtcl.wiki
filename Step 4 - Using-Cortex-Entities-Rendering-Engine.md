Here we will expand the example of [Step 3]() by adding `Tasks` a new type of object different from `TextNode`. More importantly, we will show how to use the `<cortext-entity>` dynamic render engine to display both `Tasks` and `TextNode`.  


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






