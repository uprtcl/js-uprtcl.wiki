This guide provides an overview of `js-uprtcl` and how it can help you create modular frontend applications using the Cortex Framework and that work with Evees. 

The guide will follow a practical example that shows how to integrate a reusable Cortex Module (the `Documents` module in this case) in a new app as ready-to-be-used simple text editor that can handle Evees.

You can download the code of the app created in this guide [here]().

Before starting, let's take a quick look at the overall architecture of the final application and the steps we will follow to build it.

## Cortex Framework App Architecture

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSgiajZy4NFoVgkMtTTXgDp-Cn8X9wgRHI7QylHiCI21lCeYlImND2z8EAyKOapQwQHdmaOMzZOwIZ2/pub?w=1089&amp;h=806">

These are the key elements of an application developed using the Cortex Framework:

- **Micro-Orchestrator**: A container of "dependencies" (Javascript Objects) that are made available to each other and to the application code. 

  In the Cortex Framework,the Micro-Orchestator includes two essential "groups" of dependencies: The Patterns and the Service Providers.

- **Patterns**: A Pattern is a JS Class that includes a set of functions designed to work with entities (data objects) that fullfill a given *condition*. When an entity fullfill said condition it is said that the entity *has* that pattern. 

  Patterns can be used to dynamically add multiple sets of behaviors to an entity without imposing strict conditions to the entity type and structure. One entity can *have* many patterns

- **Service Providers**: A Service Provider is a JS-Class/Service that translates specifc functionalities into instructions for a given "backend" or decentralized platform.

- **Custom Elements**: Besides the Micro-Orchestrator, the Cortex Framework registers a set of `HTMLElement` Custom Elements (web-components) in the Browser elements registry that can be directly used by HTML pages in the application.

- **Cortex Entity Dynamic Rendering Engine**: The `<cortex-entity>` web-component receives only the hash of an object and renders a lense (web-component) for displaying and handling that object. It automatically goes through the process of discovering the object data from multiple sources, matching registered patterns to the data and selecting compatible web-components to render the object.

- **Cortex Modules**: The combination of a set of Patterns, Service Providers and custom elements (Lenses) that work together is referred to as a Cortex Module. Importing a Cortex Module in your app gives you the possibility of adding ready to use features to your app.

## Outline of this Guide

We will build the app shown above in a few steps:

1. **[Step 1 - Initialize the Documents Module]()**: Initialize the Micro-Orchestrator and then load and use the `Documents` Cortex Module.
   
2. **[Step 2 - Add the Evees Module]()**: Add the `Evees` Cortex Module to have evolving and multi-perspective documents.
   
3. **[Step 3 - Add multiple Service Providers]()**: Load the `Discovery Service` to enable multi-platform multi-perspective Evee Documents. 

4. **[Step 4 - Use the Cortext Entity]()**: Add a new type of object (a `Task`) and use the `<cortex-entity>` component to dynamically render in one place an object whose type is not known in advance. 

## Packages overview

There are 5 packages that make up the necessary infrastructure to build applications using the Cortex Framework:

- [@uprtcl/micro-orchestrator](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_micro_orchestrator.html): manages modules loading, provides primitive types. 
- [@uprtcl/cortex](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html): contains the basic cortex primitives, types, reusable services and unopinionated modules.
- [@uprtcl/evees](): a cortex module to handle Evees.
- [@uprtcl/connections](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_connections.html): small package with standard [Connection](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_connections.connection.html) wrappers around centralized and decentralized backends.
- [@uprtcl/common](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_common.html): contains support modules and patterns that are usually needed for many applications (version control, access control, drafting...).







