This guide provides an overview of `js-uprtcl` and how it can help you create modular frontend applications that work with Evees. 

The guide gravitates around an practical example that shows how to integrate a resuable Cortex Module (the `Documents` module in this case) in a new app as ready-to-use simple text editor that can handle Evees.

Before starting, let's take a look at the overall architecture of the final application and the steps we will follow to build it.

## Architecture

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSgiajZy4NFoVgkMtTTXgDp-Cn8X9wgRHI7QylHiCI21lCeYlImND2z8EAyKOapQwQHdmaOMzZOwIZ2/pub?w=1089&amp;h=806">

These are the key elements of an application developed using the Cortex Framework:

- **Micro-Orchestrator**: A container of "dependencies" (Javascript Objects) that are made available to each other and to the application code. 

  In the Cortex Framework,the Micro-Orchestator includes two essential "groups" of dependencies: The Patterns and the Service Providers.

- **Patterns**: A Pattern is a JS Class that includes a set of functions designed to work with entities that fullfill a given *condition*. When an entity fullfill said condition it is said that the entity *has* that pattern. 

  Patterns are useful because they can be used to dynamically add multiple sets of behaviors to an entity without imposing strict conditions to the entity type and structure. One entity can *have* many patterns

- **Service Providers**: A Service Provider is a JS-Class/Service that translates specifc functionalities into instructions for a given "backend" or decentralized platform.

- **Custom Elements**: Besides the Micro-Orchestrator, the Cortex Framework registers a set of `HTMLElement` Custom Elements (web-components) in the Browser elements registry that can be directly used by HTML pages in the application.

- **Cortex Modules**: The combination of a set of Patterns, Service Providers and custome elements (Lenses) that work together is referred to as a Cortex Module. Importing a Cortex Module in your app gives you the possibility of adding ready to use features to your app.

## Outline of this Guide

We will build the app shown above in three steps:

1. **[Step 1 - Initialize the Documents Module]()**: Initialize the Micro-Orchestrator and then load and use the `Documents` Cortex Module.
   
2. **[Step 2 - Add the Evees Module]()**: Add the `Evees` Cortex Module to have evolving and multi-perspective documents.
   
3. **[Step 3 - Add multiple Service Providers]()**: Load the `Discovery Service` to enable multi-platform multi-perspective Evee Documents. 

4. **[Step 4 - Use the Cortext Entity]()**: Add a new type of object (a `Task`) and use the `<cortex-entity>` component to dynamically render in one place on object whose type is not known in advance. 

## [Proceed to Step 1!]()





