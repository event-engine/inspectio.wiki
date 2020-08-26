## Introduction

You may know layers from drawing and image editing tools like Photoshop. In InspectIO they work quite the same, but have a slightly different purpose. Let's imagine your team did a High Level Event Storming on InspectIO and now you would like to sketch out some first model design ideas. You'd like to do that next to the High Level Storming to use it as a reference. Anyway, next time your team wants to continue with the High Level Storming and design-level ideas would distract other team members. With layers you can have both! Sketch ideas on dedicated layers, but hide them when the team works together on the event map.

**That's just one example of using layers to better organize ongoing work on an event map.** 

## A fresh and empty board

[[/images/layers_empty_default.png|Empty Board]]

Each board has a default layer which is called `Board` by default. You'll find it in the left sidebar on the board workspace. You can rename the layer, but it is not possible to delete it (other layers are deletable, though).

## Layer Tree Structure

Layers define the top level of the workspace (sub layers are not supported yet). Beneath them the structure is automatically derived from your activities on the board. You have two frame types available (we'll add more in the future) that are related to typical software design concepts:

### Bounded Context Frame

This term is derived from Domain-Driven Design. We're not going to explain the exact DDD meaning of it, since there are whole books filled with explanation. Depending on the scope of the board, a Bounded Context in InspectIO refers to a Team, a DDD Bounded Context, a Sub-Domain, a Business Capability or a (Micro)service. It's meant to group information, concepts and design that belong together. And it's the next level in the layer tree.

### Feature Frame
Within a Bounded Context Frame you can further group elements that document a specific feature or belong to the same use case. Features are the second level below layers in the tree.

### Nesting Frames

This means, that you can nest Features Frames in Bounded Context Frames, and put Cards and other elements into them. This structure is then visible in the layers tree and gives you an higher level overview when zooming out.

 
[[/images/layers_folder_structure.gif|Folder Structure]]

