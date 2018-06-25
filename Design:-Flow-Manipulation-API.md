_**This page is a work in progress**_

# Design: Flow Manipulation API

## Purpose

Purpose of Flow Manipulation API is to extend functionality of Node-RED flow editor / runtime via unified interface for translating or modifying a flow definition.

## Use Cases and Requirement

### Inactivate all debug node in one click
<details>

#### Case description
In a flow development, a developer frequently uses debug nodes to check
messages emitted from nodes.
When development is finished, we have to disable or eliminate debug output.
However, it take time to effort to do it by hand.

![case-debugnode.png](https://github.com/node-red-hitachi/node-red/wiki/images/case-debugnode.png)


#### Requirements
- In Editor:
  - Interface for search nodes that satisfy some condition.
  - Interface for retrieving node's properties and modifying it.
  - Interface for adding button or menu item to execute bulk operation.
</details>

### Deploy to multiple Node-RED runtime
<details>

#### Case description
To increase capacity of flow processing, we could use multiple runtime for
single flow execution.  When a flow is deployed from editor,
deployment handler modifies the flow and distribute it appropriately
among runtimes.

![case-multiruntime.png](https://github.com/node-red-hitachi/node-red/wiki/images/case-multiruntime.png)

#### Requirements
- In Runtime:
  - Interface for insert a hook in deployment handler to call additional function.
  - Interface for create new flow instance for distribution.
  - Interface for insert new nodes to the flow for communicate between runtimes.
</details>

### Use Editor in Other Systems
<details>

#### Case description

Node-RED's flow editing facility makes programming easier.
If we can use Node-RED editor to write a program runs on another platform,
we could increase productivity.

![case-otherruntime.png](https://github.com/node-red-hitachi/node-red/wiki/images/case-otherruntime.png)

#### Requirements
- In Editor or runtime
  - Interface for CRUD operation for flow and contained nodes to create an abstruct syntax tree from flow definition.
  - Transpile a flow definition to another configuration file or a program written in another language.
</details>

### Generate flow from Other Configration/Definition Language
<details>

#### Case description
For integrate IoT things to Node-RED, we can use interface description Languages to
automatically generate stub to interact things.
For example, W3C Web of Things uses "Thing Description", and OCF uses "Swagger/OpenAPI"
for describe interface of Things.

![case-generation.png](https://github.com/node-red-hitachi/node-red/wiki/images/case-generation.png)

#### Requirements
- In external systems
  - create Node-RED flow definition object in a program.
  - write out flow.json file that contains skelton flows for interact with things.
</details>

## API Overview

![api-overview.png](https://github.com/node-red-hitachi/node-red/wiki/images/api-overview.png)

Flow Manipulation API is used in Editor, Runtime, and custom code module between Editor and Runtime.  A custom code module is used to modify flow definition, distribute multiple runtime, convert flow definition to configuration file of other execution environment, and so on.

- JavaScript API on browser-side
  - Create/Read/Update/Delete nodes/flows in editor
  - Serialize flow object
- Javascript API on server-side 
  - Serialize/deserialize flow object
  - Create/Read/Update/Delete nodes/flows
  - Export/Import a flow in well-defined format

In first phase, server-side module will be provided and will mainly used in custom code modules.
Similar Flow Manipulation API in browser-side is future work due to its complexity.

### Flow Model

It can be based on [Design: Flow file format v2](https://github.com/node-red/node-red/wiki/Design%3A-Flow-file-format-v2).

### Basic Operations

_To be determined_

### Bulk Operations

_To be determined_

### Utility Functions

_To be determined_

## Related works

- [Design: Flow file format v2](https://github.com/node-red/node-red/wiki/Design%3A-Flow-file-format-v2)

- [Design: Runtime Editor Split](https://github.com/node-red/node-red/wiki/Design%3A-Runtime-Editor-Split)

## Appendix

- Existing Flow-related functions(_To be described_)

- Flow Manipulation API reference(_To be described_)


