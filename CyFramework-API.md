CyFramework API
---------------

###Framework Config
This static class method produces a new CyFramework instance. It optionally takes two parameters. The first provides a list of CyComponents that would like to create state inside the framework. See the individual docementation for a component, it may require inclusion in this field. The second field provides an object that allows configuration of the default CyFramework State.

Every new CyFramework instance gets its own state. If you render the same component with two instances, they will not share state. If you render two different components that need to communicate with different instances of the framework, they will not posess any channel of communicaton. When the reference to the framework gets destroyed, so does its state.

```
var cyto = CyFramework.config()
var cyto = CyFramework.config(cyComponentList)
var cyto = CyFramework.config(cyComponentList, stateConfig)
```
####Parameters
| Name            | Value                                                                | Default |
| --------------- |----------------------------------------------------------------------| --------|
| cyComponentList | A list of all component that require Framework controlled state      | []      |
| stateConfig     | An object with state names as keys and state configuration as values | {}      |

####RETURNS: A new CyFramework instance with a freshs state tree
---
###Render Methods
The render method take a dom node and attachs the CyComponent to the node. The render method optionally takes up to two additonal parameters. The first accepts a properties object that will be passed to the CyComponent when it's rendered. The second accepts a list of additonal CyComponents that the rendered CyComponent may attach to itself.
```
cyto.render(cyComponent, element)

cyto.render(cyComponent, element, properties)

cyto.render(cyComponent, element, properties, children)
```
####Parameters
| Name          | Value                                                       | Default    |
| ------------- |-------------------------------------------------------------| -----------|
| cyComponent   | A CyComponent                                               | *Required* |
| element       | A dom element (such as document.getElemtentById('my-div'))  | *Required* |
| properties    | An object with configuration properties for the CyComponent | {}         |
| children      | A list of CyComponents                                      | []         |

####RETURNS: An undefined value
---
###State
CyComponents share state with one another by using the same portions of a CyFrameworks state tree. CyFramework uses also have access to this tree through a method that returns the entire state of the CyFramework instance as an object with keys representing each state subtree.

```
cyto.getState()
```

####RETURNS: A state object representing the state of every CyComponent
---
###Dispatch
CyComponents communicate with the CyFrameworks state by dispatching actions by using functions called action creators that return actions as objects. A CyFramework user can not only observe the framework state, but also dispatch actions themselves. To dispatch an action, you compose an action creator, which you will find documented with the state that you're trying to mutate, with the dispatch function.
```
cyto.dispatch(actionCreator)
```
####Parameters
| Name               | Value                                                         | Default    |
| ------------------ |---------------------------------------------------------------| -----------|
| actionCreator      | A function that returns an action that a store can understand | *Required* |
####RETURNS: An undefined value