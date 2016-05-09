There's often a need to store and share related chunks of data in a front end web application. For example, many CyComponents need to share a collection of objects that represent networks. Some CyComponents modify this collection by allowing users to edit networks, and others simply display network data in a graphical or tabular format. It would become very expensive to hold a copy of the network data in each Component, and handle the complexity of exchanging data between CyComponents and CyComponent users. 

**CyStores allows you to store your data in once place that all interested parties can access, and provide a well defined API for mutating your data.**

CyStores come in two flavors:
 * Internal CyStore - A CyStore which a CyComponent creates for itself to handle state that only makes sense for that Component, like internal bookeeping of button clicks, toggles, etc. 
 * External CyStore - A CyStore that stands by itself, with many consumers. 

When you initialize your CyFramework, you can optionally pass external CyStores to the framework for it to handle. You can also pass CyComponents, which can then register their own internal CyStores. 



A CyStore allows user created web applications, CyComponents, and other services to store and share state. A CyStore defines:
 * An initial state, from a rudimentary value to a complex object tree, that gets stored in the CyFramework when its initialized
 * A series of functions called action creators, that create actions the store can use to transition from one state to the next.

