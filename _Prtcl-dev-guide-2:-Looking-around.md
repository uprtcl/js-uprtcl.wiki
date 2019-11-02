All the code in _Prtcl is intended to be reusable, configurable and extendable as much as possible. However, joining all the stack together results in fully ready and functional modules that can be composed together to build bigger applications.

This allows for a wide range of different strategies when using these tools. When navigating this guide, you'll often be offered more than one way to proceed (remember _Choose Your Own Adventure_ books?). The only thing you have to remember is that the higher the number of the step, the more advanced its guide is. 

Here is your first choice: 

- If you want to configure and use already developed modules, go to [3 - Configuring-service-providers](https://github.com/uprtcl/js-uprtcl/wiki/_Prtcl-dev-guide-3:-Configuring-service-providers).
- If you want to configure and use separate components and services without using the modules, go to [TBD]
- If you want to learn how to develop and add your own service providers, go [TBD]
- If you want to learn how to extend the modues with custom functionality, go to [TBD]
- If you want to learn how to build your own modules, go to [TBD]

Ah! And before you go on your adventure, maybe you should prepare by reading the [Cortex framework documentation and vision](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html). Things will make much more sense with that vision in mind.

## Packages overview

There are 3 packages that make up the necessary infrastructure to build applications using Cortex modules:

- [@uprtcl/micro-orchestrator](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_micro_orchestrator.html): manages modules loading, provides primitive types. 
- [@uprtcl/cortex](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_cortex.html): contains the basic cortex primitives, types, reusable services and unopinionated modules.
- [@uprtcl/connections](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_connections.html): small package with standard [Connection](https://uprtcl.github.io/js-uprtcl/classes/_uprtcl_connections.connection.html) wrappers around centralized and decentralized backends.

The package [@uprtcl/common](https://uprtcl.github.io/js-uprtcl/modules/_uprtcl_common.html): contains opinionated basic modules and patterns needed for many applications (version control, access control, drafting...). This is were the current implementation of web client of the [_Prtcl](https://github.com/uprtcl/spec) is.
