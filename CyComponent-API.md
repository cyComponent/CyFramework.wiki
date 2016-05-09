This document details exactly what it means to be a CyComponent. It's the interface one must implement in order to make a Component compatible with the CyFramework and related tools.

Currently, it's a very easy API to implement. You simply need to export one valid React component to be rendered, and an object containing zero or more stores that the component will use during its lifetime.

Exports
-------
####Component 

Value: A valid React component

####Stores
Value: An object with store names as keys and store objects as values. See the [store api](https://github.com/cyComponent/cyFramework/wiki/CyStore-API) for details.