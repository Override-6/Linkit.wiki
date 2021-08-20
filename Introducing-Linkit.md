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

    
   