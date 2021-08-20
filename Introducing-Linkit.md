# What is Linkit ?
Linkit is a framework meant for network uses. //TODO: Continue this part
# Requirements
* Linkit needs a modern Java version to execute (Java > 11) 
* Linkit needs an access to Unsafe
   * Used for Serialisation, synchronized objects allocation, and by Reactor in order to run faster.
* Linkit may have an access to the file system in order to cache needed resources
   * Generated classes used for object synchronization, scripting and ".bhv" language code integration are stored in a folder in order to avoid the class generators to compile classes each time.

## Dependencies
* Reactor
* Google Gson
* Scala 2.13.6
   * Scala-library
   * Scala-reflection
   * Scala compiler
* Java compiler (not requiered)

# Architecture Overview
## Modules
The architecture of the Linkit Framework is actually simple :
You have the API, that contains all the abstraction, then the Engine Module, that implements the API and abstracts a part of the connection management for the Server and Clients modules.
## Application
As for the modules, you have the ApplicationContext interface defined in the API, then the LinkitApplication, which is an abstract class that defines most of the Engine's code, and finally the ServerApplication and ClientApplication that handles the connections
   