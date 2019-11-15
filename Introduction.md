This guide provides an overview of `js-uprtcl` and how it can help you create modular frontend applications that work with Evees. 

The guide gravitates around an practical example that shows how to integrate a resuable Cortex Module (the `Documents` module in this case) in a new app as ready-to-use simple text editor that can handle Evees.

## Application Architecture

Before starting, let's take a look at the overall architecture of the final application and the steps we will follow to build it:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSgiajZy4NFoVgkMtTTXgDp-Cn8X9wgRHI7QylHiCI21lCeYlImND2z8EAyKOapQwQHdmaOMzZOwIZ2/pub?w=1089&amp;h=806">

These are the key elements of an application developed using the Cortex Framework:

- **Micro-Orchestrator**: The application uses a Micro-Orchestrator that serves as a container of "dependencies" (Javascript Objects) that are made available to each other and to the application code. 

  In the Cortex Framework,the Micro-Orchestator includes two essential "groups" of dependencies: The Patterns and the Service Providers.

- **Patterns**: A Pattern is a JS Class that includes a set of functionalities designed to work with entities that fullfill a given *condition*. When an entity fullfill said condition it is said that the entity *has* that pattern. 

  Patterns are useful because they can be used to dynamically add multiple functionalities to an entity without imposing strict conditions to the entity type and structure. One entity can *have* many patterns

- **Service Providers**: A Service Provider is a JS-Class that implements a given interface and translate it to the specific needs of a given "backend" or any other storage service.

- **Custom Elements**: In addition, the Cortex Framework registers a set of `HTMLElement` Custom Elements in the Browser elements registry that can be directly used by the application.


