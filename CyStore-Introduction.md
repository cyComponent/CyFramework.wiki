There're often a need to store and share related chunks of data in a front end web application, For example, many CyComponents need to share a collection of objects that represent networks. Some CyComponents modify this collection by allowing users to edit networks, and others simply display network data in a graphical or tabular format. **It would become very expensive to hold a copy of the network data in each Component, and handle the complexity of exchanging data between widgets.**



A CyStore allows user created web applications, CyComponents, and other services to store and share state. A CyStore defines:
 * An initial state, from a rudimentary value to a complex object tree, that gets stored in the CyFramework when its initialized
 * A series of functions called action creators, that create actions the store can use to transition from one state to the next.

